1. UiccController收到以下三条消息的时候：

1）IccStatus变化的主动上报： EVENT_ICC_STATUS_CHANGED
```
F:\ubuntu\code\android-p\frameworks\opt\telephony\src\java\com\android\internal\telephony\uicc\UiccController.java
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



