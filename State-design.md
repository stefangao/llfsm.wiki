void onEnter()
int onEventProc()
void onHeartBeat()
void onExit()

State::setEventProc(std::function<void(const std::string& evtName, const EvtData& evtData> func);