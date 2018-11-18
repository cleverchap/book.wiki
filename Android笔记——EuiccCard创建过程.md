1. UiccController收到以下三条消息的时候：

1）IccStatus变化的主动上报： EVENT_ICC_STATUS_CHANGED
```
frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\UiccController.java
case EVENT_ICC_STATUS_CHANGED:
    if (DBG) log("Received EVENT_ICC_STATUS_CHANGED, calling getIccCardStatus");
    mCis[phoneId].getIccCardStatus(obtainMessage(EVENT_GET_ICC_STATUS_DONE,
        phoneId));
    break;
```
2）Radio状态变为Available或者On：EVENT_RADIO_AVAILABLE or EVENT_RADIO_ON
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
3）SIM卡信息刷新（为RESET或INIT时）：EVENT_SIM_REFRESH
```
    private void onSimRefresh(AsyncResult ar, Integer index) {
        // The card status could have changed. Get the latest state.
        mCis[index].getIccCardStatus(obtainMessage(EVENT_GET_ICC_STATUS_DONE, index));
    }
```
会触发向底层IccCardStatus的查询。

2. 根据当前配置的Radio版本号不同，底层会返回上层不同的数据格式。目前telephony已经有两套代码，Google的RIL仓下只有一套代码，暂时不知道Google是什么意思。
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
4. 这里有一个比较有意思的事，在Google最新的Master分支代码，有一个和这个很像的case EVENT_GET_SLOT_STATUS_DONE -> onGetSlotStatusDone(); 经过分析代码，找到了一个新类：IccSlotStatus。该类包含了IccCardStatus，并且新增了一些字段，如atr、iccid、eid等。该类定义如下：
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
但是Google相关的代码并没有准备好（如UiccSlot中的update方法还没有创建EuiccCard或者UiccCard类）。这里感觉Google是想用这个新类替代老的IccCardStatus。这里暂时不管它，继续看IccCardStatus更新的流程。
```
    public void update(CommandsInterface ci, IccSlotStatus iss) {
        // ...
        // TODO: (b/79432584) Create UiccCard or EuiccCard object here.
        // Right now It's OK not creating it because Card status update will do it.
        // But we should really make them symmetric.
```
