# Welcome to the fake-sender wiki!

### Why?
You can save your money :-)

This tool can be used for testing of sms or email sending. You can send messages in FakeSender INSTEAD of real sender or gateway in test environment of your application.

### How to run:

```
git clone https://github.com/FrameBassman/fake-sender
cd fake-sender/FakeSender.Api
dotnet run
```
or just use [docker image](https://hub.docker.com/r/framebassman/fake-sender) from hub.docker.com

### How to use:
Navigate to http://localhost:5050 (if you run it by dotnet) or http://%your docker ip%:5050, and you can see the following:

![FakeSender swagger](https://i.gyazo.com/0db3967a3900f95e19cd060cfea92bdc.png)

This is swagger of FakeSender Api. You can push some message (like sms or email) via this swagger UI via HTTP POST method. FakeSender saves you message. You can get this message via HTTP GET method.

### List of emulations of real services
| Type | Service |
| ------------- |:-------------:|
| sms | [SMS.RU](https://sms.ru)|
||to be continued..|

