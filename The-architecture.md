
‘Legacy’ EveHQ is a Windows application. You can’t run it on Mac OS or Linux. At least without some additional efforts like using virtual machines. There are many tools on the Net represented as WEB-sites. EveHQ in contrast is a standalone application. And it will remain a standalone application. It has some advantages over WEB-application:

* You don’t need to be connected to the Net to use it.
* Hosting of a WEB-application costs money. This price rising with rising of popularity of the application. It is the reason why useful WEB-applications disappear from time to time. Just remember EVE-Central.
* Your data always with you in a safe (until you make backups) and secured (until you care about your security) place. Just remember about fittings lost on Osmium (they backed up data on the same physical drive).
EveHQ NG will support all 3 main operation systems: Windows, Linux and Mac OS. The GUI part will be developed as an Electron application using Angular 5+. The main business-logic will be developed using .NET Core. These two parts will communicate to each other using REST WEB-service on ASP.NET Core (from GUI to business-logic) and SignalR (from business-logic to GUI).

I want to make it localizable. But I will not localize it by myself. May be only into Russian because I’m a Russian native-speaker. Other translations should be done by community if they needed.

I want to make EveHQ NG modular as much as possible to let people to develop and add modules as needed. For instance I have no glue what a corporation CEO needs. May be some of them will develop a module. There will be a shell that will be used by all modules.

EveHQ NG will use SSO, ESI, SDE and game logs. It will receive some data from clipboard in text and image formats.