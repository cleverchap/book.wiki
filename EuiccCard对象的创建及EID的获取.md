1. `UiccController`收到以下三条消息的时候：

1）`IccStatus`变化的主动上报： `EVENT_ICC_STATUS_CHANGED`
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\UiccController.java
case EVENT_ICC_STATUS_CHANGED:
    if (DBG) log("Received EVENT_ICC_STATUS_CHANGED, calling getIccCardStatus");
    mCis[phoneId].getIccCardStatus(obtainMessage(EVENT_GET_ICC_STATUS_DONE,
        phoneId));
    break;
```
2）`Radio`状态变为`Available`或者`On`：`EVENT_RADIO_AVAILABLE` or `EVENT_RADIO_ON`
```
   case EVENT_RADIO_AVAILABLE:
   case EVENT_RADIO_ON:
       if (DBG) {
           log("Received EVENT_RADIO_AVAILABLE/EVENT_RADIO_ON, calling "
               + "getIccCardStatus");
       }
       mCis[phoneId].getIccCardStatus(obtainMessage(EVENT_GET_ICC_STATUS_DONE,
           phoneId));
```
3）`SIM`卡信息刷新（为`RESET`或`INIT`时）：`EVENT_SIM_REFRESH`
```
    private void onSimRefresh(AsyncResult ar, Integer index) {
        // The card status could have changed. Get the latest state.
        mCis[index].getIccCardStatus(obtainMessage(EVENT_GET_ICC_STATUS_DONE, index));
    }
```
会触发向底层`IccCardStatus`的查询。

2. 根据当前配置的`Radio`版本号不同，底层会返回上层不同的数据格式。目前`telephony`已经有两套代码，`Google`的`RIL`仓下只有一套代码，暂时不知道`Google`是什么意思。
```
hardware\ril\libril\ril_service.cpp
int radio::getIccCardStatusResponse(int slotId,
                                   int responseType, int serial, RIL_Errno e,
                                   void *response, size_t responseLen) {
    if (radioService[slotId]->mRadioResponse != NULL) {
        RadioResponseInfo responseInfo = {};
        populateResponseInfo(responseInfo, serial, responseType, e);
        CardStatus cardStatus = {};
        RIL_CardStatus_v6 *p_cur = ((RIL_CardStatus_v6 *) response);
        if (response == NULL || responseLen != sizeof(RIL_CardStatus_v6)
                || p_cur->gsm_umts_subscription_app_index >= p_cur->num_applications
                || p_cur->cdma_subscription_app_index >= p_cur->num_applications
                || p_cur->ims_subscription_app_index >= p_cur->num_applications) {
            RLOGE("getIccCardStatusResponse: Invalid response");
            if (e == RIL_E_SUCCESS) responseInfo.error = RadioError::INVALID_RESPONSE;
        } else {
            cardStatus.cardState = (CardState) p_cur->card_state;
            cardStatus.universalPinState = (PinState) p_cur->universal_pin_state;
            cardStatus.gsmUmtsSubscriptionAppIndex = p_cur->gsm_umts_subscription_app_index;
            cardStatus.cdmaSubscriptionAppIndex = p_cur->cdma_subscription_app_index;
            cardStatus.imsSubscriptionAppIndex = p_cur->ims_subscription_app_index;

            RIL_AppStatus *rilAppStatus = p_cur->applications;
            cardStatus.applications.resize(p_cur->num_applications);
            AppStatus *appStatus = cardStatus.applications.data();
#if VDBG
            RLOGD("getIccCardStatusResponse: num_applications %d", p_cur->num_applications);
#endif
            for (int i = 0; i < p_cur->num_applications; i++) {
                appStatus[i].appType = (AppType) rilAppStatus[i].app_type;
                appStatus[i].appState = (AppState) rilAppStatus[i].app_state;
                appStatus[i].persoSubstate = (PersoSubstate) rilAppStatus[i].perso_substate;
                appStatus[i].aidPtr = convertCharPtrToHidlString(rilAppStatus[i].aid_ptr);
                appStatus[i].appLabelPtr = convertCharPtrToHidlString(
                        rilAppStatus[i].app_label_ptr);
                appStatus[i].pin1Replaced = rilAppStatus[i].pin1_replaced;
                appStatus[i].pin1 = (PinState) rilAppStatus[i].pin1;
                appStatus[i].pin2 = (PinState) rilAppStatus[i].pin2;
            }
        }

        Return<void> retStatus = radioService[slotId]->mRadioResponse->
                getIccCardStatusResponse(responseInfo, cardStatus); // 调用到上层RadioResponse的getIccCardStatusResponse接口。
                                                                    // 而_1_2的接口暂时没有用到。
        radioService[slotId]->checkReturnStatus(retStatus);
    } else {
        RLOGE("getIccCardStatusResponse: radioService[%d]->mRadioResponse == NULL", slotId);
    }

    return 0;
}
```
3. 上层收到底层的回复时，会触发卡信息的更新。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\UiccController.java
    case EVENT_GET_ICC_STATUS_DONE:
        if (DBG) log("Received EVENT_GET_ICC_STATUS_DONE");
        onGetIccCardStatusDone(ar, phoneId);
        break;

    private synchronized void onGetIccCardStatusDone(AsyncResult ar, Integer index) {
        // ...
        mUiccSlots[slotId].update(mCis[index], status, index);

```
4. 这里有一个比较有意思的事，在`Google`最新的`Master`分支代码，有一个和这个很像的`case EVENT_GET_SLOT_STATUS_DONE -> onGetSlotStatusDone()`; 经过分析代码，找到了一个新类：`IccSlotStatus`。该类包含了`IccCardStatus`，并且新增了一些字段，如`atr`、`iccid`、`eid`等。该类定义如下：
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\IccSlotStatus.java
/**
 * This class represents the status of the physical UICC slots.
 */
public class IccSlotStatus {

    public enum SlotState {
        SLOTSTATE_INACTIVE,
        SLOTSTATE_ACTIVE;
    }

    public IccCardStatus.CardState  cardState;
    public SlotState  slotState;
    public int        logicalSlotIndex;
    public String     atr;
    public String     iccid;
    public String     eid;
```
5. 但是`Google`相关的代码并没有准备好（如`UiccSlot`中的`update`方法还没有创建`EuiccCard`或者`UiccCard`类）。这里感觉`Google`是想用这个新类替代老的`IccCardStatus`。这里暂时不管它，继续看`IccCardStatus`更新的流程。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\UiccSlot.java
    public void update(CommandsInterface ci, IccSlotStatus iss) {
        // ...
        // TODO: (b/79432584) Create UiccCard or EuiccCard object here.
        // Right now It's OK not creating it because Card status update will do it.
        // But we should really make them symmetric.
```
6. （上接3）`UiccSlot`更新。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\UiccSlot.java
    public void update(CommandsInterface ci, IccCardStatus ics, int phoneId) {
        if (DBG) log("cardStatus update: " + ics.toString());
        synchronized (mLock) {
            CardState oldState = mCardState;
            mCardState = ics.mCardState;
            mIccId = ics.iccid;
            mPhoneId = phoneId;
            parseAtr(ics.atr); // 解析ATR，是从IccStatusChange带上来的
            mCi = ci;

            int radioState = mCi.getRadioState();
            if (DBG) {
                log("update: radioState=" + radioState + " mLastRadioState=" + mLastRadioState);
            }

            if (absentStateUpdateNeeded(oldState)) {
                updateCardStateAbsent();
            // Because mUiccCard may be updated in both IccCardStatus and IccSlotStatus, we need to
            // create a new UiccCard instance in two scenarios:
            //   1. mCardState is changing from ABSENT to non ABSENT.
            //   2. The latest mCardState is not ABSENT, but there is no UiccCard instance.
            } else if ((oldState == null || oldState == CardState.CARDSTATE_ABSENT
                    || mUiccCard == null) && mCardState != CardState.CARDSTATE_ABSENT) {
                // No notifications while radio is off or we just powering up
                if (radioState == TelephonyManager.RADIO_POWER_ON
                        && mLastRadioState == TelephonyManager.RADIO_POWER_ON) {
                    if (DBG) log("update: notify card added");
                    sendMessage(obtainMessage(EVENT_CARD_ADDED, null));
                }

                // card is present in the slot now; create new mUiccCard
                if (mUiccCard != null) {
                    loge("update: mUiccCard != null when card was present; disposing it now");
                    mUiccCard.dispose();
                }

                if (!mIsEuicc) {
                    mUiccCard = new UiccCard(mContext, mCi, ics, mPhoneId, mLock);
                } else {
                    mUiccCard = new EuiccCard(mContext, mCi, ics, phoneId, mLock); // <--
                }
            } else {
                if (mUiccCard != null) {
                    mUiccCard.update(mContext, mCi, ics);
                }
            }
            mLastRadioState = radioState;
        }
    }
```
7. 新建`EuiccCard`对象。新版的`Radio`，`IccCardStatus`自带`EID`消息，不用查询；旧版的不带，需要查询。`Google`在P版本上`Radio`版本号是`1.1`，就不带这个`EID`。这段代码也是P版本后期（`master`分支）加上来的。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\EuiccCard.java
   public EuiccCard(Context c, CommandsInterface ci, IccCardStatus ics, int phoneId, Object lock) {
        super(c, ci, ics, phoneId, lock);
        // TODO: Set supportExtendedApdu based on ATR. // 这个TODO不要忘记，是个坑
        mApduSender = new ApduSender(ci, ISD_R_AID, false /* supportExtendedApdu */);

        if (TextUtils.isEmpty(ics.eid)) {
            loge("no eid given in constructor for phone " + phoneId);
            loadEidAndNotifyRegistrants();  // <-- 如果EID为空（IccCardStatus未携带，一般是因为Radio版本不满足），则去向ESIM卡查询EID
        } else {
            mEid = ics.eid; // Radio版本大于等于1.2，IccCardStatus自带EID消息
            mCardId = ics.eid;
        }
    }
    
    @VisibleForTesting(visibility = VisibleForTesting.Visibility.PRIVATE)
    protected void loadEidAndNotifyRegistrants() {
        Handler euiccMainThreadHandler = new Handler();
        AsyncResultCallback<String> cardCb = new AsyncResultCallback<String>() {
            @Override
            public void onResult(String result) {
                if (mEidReadyRegistrants != null) {
                    mEidReadyRegistrants.notifyRegistrants(new AsyncResult(null, null, null));
                }
            }

            @Override
            public void onException(Throwable e) {
                // Still notifying registrants even getting eid fails.
                if (mEidReadyRegistrants != null) {
                    mEidReadyRegistrants.notifyRegistrants(new AsyncResult(null, null, null));
                }
                mEid = "";
                mCardId = "";
                Rlog.e(LOG_TAG, "Failed loading eid", e);
            }
        };
        getEid(cardCb, euiccMainThreadHandler); // <--
    }
```
8. 一路走过来，一直调到`ApduSender`里的`send`方法。第一步在`mOpenChannel.invoke()`里面OpenChannel。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\apdu\ApduSender.java
    public void send(
            RequestProvider requestProvider,
            AsyncResultCallback<byte[]> resultCallback,
            Handler handler) {
        // ...
        mOpenChannel.invoke(mAid, new AsyncResultCallback<IccOpenLogicalChannelResponse>() {
            @Override
            public void onResult(IccOpenLogicalChannelResponse openChannelResponse) {
                sendCommand(builder.getCommands(), 0 /* index */, resultCallback, handler); // 见下第11条
        }, handler); // <--
```
9. `AsyncMessageInvocation`是一个抽象类，具体的实现类是在`OpenLogicalChannelInvocation`里。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\async\AsyncMessageInvocation.java
    public final void invoke(
            Request request, AsyncResultCallback<Response> resultCallback, Handler handler) {
        Handler h = new Handler(handler.getLooper(), this);
        sendRequestMessage(request, h.obtainMessage(0, resultCallback)); // <--
    }

frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\apdu\OpenLogicalChannelInvocation.java
    @Override
    protected void sendRequestMessage(String aid, Message msg) {
        mCi.iccOpenLogicalChannel(aid, 0, msg); // <--
    }
```
10. 之后就是调用`RILC`的接口了：
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\RIL.java
    @Override
    public void iccOpenLogicalChannel(String aid, int p2, Message result) {
        IRadio radioProxy = getRadioProxy(result);
        if (radioProxy != null) {
            RILRequest rr = obtainRequest(RIL_REQUEST_SIM_OPEN_CHANNEL, result,
                    mRILDefaultWorkSource);

            if (RILJ_LOGD) {
                if (Build.IS_DEBUGGABLE) {
                    riljLog(rr.serialString() + "> " + requestToString(rr.mRequest) + " aid = " + aid
                            + " p2 = " + p2);
                } else {
                    riljLog(rr.serialString() + "> " + requestToString(rr.mRequest));
                }
            }

            try {
                radioProxy.iccOpenLogicalChannel(rr.mSerial, convertNullToEmptyString(aid), p2); // <--
            } catch (RemoteException | RuntimeException e) {
                handleRadioProxyExceptionForRR(rr, "iccOpenLogicalChannel", e);
            }
        }
    }
```
11. 第二步，调用`sendCommand()`向底层发送数据。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\apdu\ApduSender.java
    private void sendCommand(
            List<ApduCommand> commands,
            int index,
            AsyncResultCallback<byte[]> resultCallback,
            Handler handler) {
        ApduCommand command = commands.get(index);
        mTransmitApdu.invoke(command, new AsyncResultCallback<IccIoResult>() { // <--
            @Override
            public void onResult(IccIoResult response) {
```

12. `mTransmitApdu.invoke`会调用抽象函数`sendRequestMessage`，在实现类中：
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\apdu\TransmitApduLogicalChannelInvocation.java
    @Override
    protected void sendRequestMessage(ApduCommand command, Message msg) {
        Rlog.v(LOG_TAG, "Send: " + command);
        mCi.iccTransmitApduLogicalChannel(command.channel, command.cla | command.channel,
                command.ins, command.p1, command.p2, command.p3, command.cmdHex, msg); // <-- 详见下13
    }
```
13. 这里看出原生代码有一个bug。`iccTransmitApduLogicalChannel`的第二个参数是`cla`，这里是`cla | channel`。这样下发到RILC的数据会有问题的，概率性返回`ERROR`。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\RIL.java
    public void iccTransmitApduLogicalChannel(int channel, int cla, int instruction,
                                              int p1, int p2, int p3, String data,
                                              Message result) {
        if (channel <= 0) {
            throw new RuntimeException(
                    "Invalid channel in iccTransmitApduLogicalChannel: " + channel);
        }

        IRadio radioProxy = getRadioProxy(result);
        if (radioProxy != null) {
            RILRequest rr = obtainRequest(RIL_REQUEST_SIM_TRANSMIT_APDU_CHANNEL, result,
                    mRILDefaultWorkSource);

            // ...

            SimApdu msg = createSimApdu(channel, cla, instruction, p1, p2, p3, data);

            try {
                radioProxy.iccTransmitApduLogicalChannel(rr.mSerial, msg); // <--
            } catch (RemoteException | RuntimeException e) {
                handleRadioProxyExceptionForRR(rr, "iccTransmitApduLogicalChannel", e);
            }
        }
    }
```
14. 底层消息回来之后，会走到`onResult()`的回调函数里。 
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\apdu\ApduSender.java

    private void sendCommand(
            List<ApduCommand> commands,
            int index,
            AsyncResultCallback<byte[]> resultCallback,
            Handler handler) {
        ApduCommand command = commands.get(index);
        mTransmitApdu.invoke(command, new AsyncResultCallback<IccIoResult>() {
            @Override
            public void onResult(IccIoResult response) { // <--
                // A long response may need to be fetched by multiple following-up APDU
                // commands. Makes sure that we get the complete response.
                getCompleteResponse(command.channel, response, null /* responseBuilder */,
                        new AsyncResultCallback<IccIoResult>() {
                            @Override
                            public void onResult(IccIoResult fullResponse) {
                                logv("Full APDU response: " + fullResponse);

                                int status = (fullResponse.sw1 << 8) | fullResponse.sw2;
                                if (status != STATUS_NO_ERROR) { // <-- 详见下15
                                    closeAndReturn(command.channel, null /* response */,
                                            new ApduException(status), resultCallback, handler); // <-- 详见下16
                                    return;
                                }

                                // Last command
                                if (index == commands.size() - 1) {
                                    closeAndReturn(command.channel, fullResponse.payload,
                                            null /* exception */, resultCallback, handler);
                                    return;
                                }

                                // Sends the next command
                                sendCommand(commands, index + 1, resultCallback, handler);
                            }
                        }, handler);
            }
        }, handler);
    }
```
15. 这里看出原生代码的另一个bug，在判断`IccIoResult`的返回结果时，只判断了`0x9000`。而实际上在`IccIoResult.getErrorString()`的错误码定义里，`0x90,0x91,0x92（部分）`都是`success`的。同样的，我们从EUICC的协议规范也可以看到这一点（此处省略）。
```
    private String getErrorString() {
        // Errors from 3gpp 11.11 9.4.1
        // Additional Errors from ETSI 102.221
        //
        // All error codes below are copied directly from their respective specification
        // without modification except in cases where necessary string formatting has been omitted.
        switch(sw1) {
            case 0x90: return null; // success
            case 0x91: return null; // success
            //Status Code 0x92 has contradictory meanings from 11.11 and 102.221 10.2.1.1
            case 0x92:
                if (sw2 >> 4 == 0) {
                    return "command successful but after using an internal update retry routine";
                }
                switch(sw2) {
                    case 0x40: return "memory problem";
                }
                break;
```
16. 第三步，如果没有其他命令要发送，关闭Channel（在14.中的`closeAndReturn`）。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\apdu\ApduSender.java
    private void closeAndReturn(
            int channel,
            @Nullable byte[] response,
            @Nullable Throwable exception,
            AsyncResultCallback<byte[]> resultCallback,
            Handler handler) {
        mCloseChannel.invoke(channel, new AsyncResultCallback<Boolean>() { // <--
            @Override
            public void onResult(Boolean aBoolean) {
                synchronized (mChannelLock) {
                    mChannelOpened = false;
                }

                if (exception == null) {
                    resultCallback.onResult(response);
                } else {
                    resultCallback.onException(exception);
                }
            }
        }, handler);
    }
    
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\apdu\CloseLogicalChannelInvocation.java
    @Override
    protected void sendRequestMessage(Integer channel, Message msg) {
        Rlog.v(LOG_TAG, "Channel: " + channel);
        mCi.iccCloseLogicalChannel(channel, msg); // <--
    }

frameworks\opt\telephony\src\java\com\android\internal\telephony\RIL.java
    @Override
    public void iccCloseLogicalChannel(int channel, Message result) {
        IRadio radioProxy = getRadioProxy(result);
        if (radioProxy != null) {
            RILRequest rr = obtainRequest(RIL_REQUEST_SIM_CLOSE_CHANNEL, result,
                    mRILDefaultWorkSource);

            if (RILJ_LOGD) {
                riljLog(rr.serialString() + "> " + requestToString(rr.mRequest) + " channel = "
                        + channel);
            }

            try {
                radioProxy.iccCloseLogicalChannel(rr.mSerial, channel); // <--
            } catch (RemoteException | RuntimeException e) {
                handleRadioProxyExceptionForRR(rr, "iccCloseLogicalChannel", e);
            }
        }
    }
```

17. `EuiccCard`收到返回结果。刷新值并且通知其他注册回调的模块。
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\euicc\EuiccCard.java

    public void getEid(AsyncResultCallback<String> callback, Handler handler) {
        if (mEid != null) {
            AsyncResultHelper.returnResult(mEid, callback, handler);
            return;
        }
        sendApdu(
                newRequestProvider((RequestBuilder requestBuilder) ->
                        requestBuilder.addStoreData(Asn1Node.newBuilder(Tags.TAG_GET_EID)
                                .addChildAsBytes(Tags.TAG_TAG_LIST, new byte[] {Tags.TAG_EID})
                                .build().toHex())),
                (byte[] response) -> {
                    String eid = IccUtils.bytesToHexString(parseResponse(response)
                            .getChild(Tags.TAG_EID).asBytes());
                    synchronized (mLock) {
                        mEid = eid;      // <-- EID的结果回来记录
                        mCardId = eid;
                    }
                    return eid;
                },
                callback, handler);

    @VisibleForTesting(visibility = VisibleForTesting.Visibility.PRIVATE)
    protected void loadEidAndNotifyRegistrants() {
        Handler euiccMainThreadHandler = new Handler();
        AsyncResultCallback<String> cardCb = new AsyncResultCallback<String>() {
            @Override
            public void onResult(String result) {
                if (mEidReadyRegistrants != null) {
                    mEidReadyRegistrants.notifyRegistrants(new AsyncResult(null, null, null));       // <-- EID的结果通知其他注册监听的模块
                }
            }

            @Override
            public void onException(Throwable e) {
                // Still notifying registrants even getting eid fails.
                if (mEidReadyRegistrants != null) {
                    mEidReadyRegistrants.notifyRegistrants(new AsyncResult(null, null, null));
                }
                mEid = "";
                mCardId = "";
                Rlog.e(LOG_TAG, "Failed loading eid", e);
            }
        };
        getEid(cardCb, euiccMainThreadHandler);
    }
```
18. 目前原生代码中，`UiccProfile`有注册`EID_READY`的消息。主要是更新`ESIM卡`状态。
```
    @VisibleForTesting
    public final Handler mHandler = new Handler() {
        @Override
        public void handleMessage(Message msg) {
            // ...
            switch (msg.what) {
                case EVENT_NETWORK_LOCKED:
                    mNetworkLockedRegistrants.notifyRegistrants();
                    // intentional fall through
                case EVENT_RADIO_OFF_OR_UNAVAILABLE:
                case EVENT_ICC_LOCKED:
                case EVENT_APP_READY:
                case EVENT_RECORDS_LOADED:
                case EVENT_EID_READY:          // <--
                    if (VDBG) log("handleMessage: Received " + msg.what);
                    updateExternalState();
                    break;
```
（本章完）