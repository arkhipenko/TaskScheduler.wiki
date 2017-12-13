# API DOCUMENTATION
## STATUS REQUEST:
### CREATION:
* StatusRequest()
* void setWaiting(unsigned int aCount = 1)
* bool signal(int aStatus)
* bool signalComplete (int aStatus)
* bool pending()
* bool completed()
* int getStatus()
* int getCount()