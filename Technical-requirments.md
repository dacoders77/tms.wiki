<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-31cc87b6-7fff-5316-35f2-bf7c4980a520"><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:24pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Stock Market AI Trading Botls</span></p><br /><p dir="ltr" style="line-height:1.2;margin-top:4pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:'Proxima Nova',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:1pt solid #38761d;display:inline-block;overflow:hidden;width:624px;height:7px;"><img title="Горизонтальная линия" src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXct92ePFX4pcQ171ti7Nsg-krkwWbKPzDR-SCy38bNwJvxA3EKHByP4slCgY5AWMlWukzMhAISoVQnOj_cVmH6Bbdu85V31HXpFfVHBqGleo_Y3BgZcJrke_srVRoQquDef0e3RTODqrBGiKmIi9aUmPQ?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="7" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:18pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Software Requirements&nbsp;</span></p><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:18pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Specification</span></p><br /><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:18pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">V.0.0.7</span></p><br /><br /><br /><br /><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:18pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4/20/2019</span></p><br /><br /><br /><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:24pt;font-family:Calibri,sans-serif;color:#38761d;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Boris B. Voinov, DaCoders</span></p><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:16pt;font-family:Calibri,sans-serif;color:#38761d;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Prepared for Thomas Pedersen</span></p><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><a href="https://www.tradeworks.io/" style="text-decoration:none;"><span style="font-size:16pt;font-family:Calibri,sans-serif;color:#38761d;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">www.tradeworks.io</span></a></p><p dir="ltr" style="line-height:1.2;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Calibri,sans-serif;color:#38761d;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Copenhagen, Denmark</span></p><br /><br /><br /><p dir="ltr" style="line-height:1.2;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:16pt;font-family:Calibri,sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Revision History</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Date | Description | Author | Comments
-- | -- | -- | --
8/14/2019 | Basic initial version | Boris Voinov | To be reviewed
9/1/2019 | Revision | Boris Voinov | Architecture scheme added
4/20/2020 | New set of features | Boris Voinov | New tech requirements added
  |   |   |  

</div><br /><h1 dir="ltr" style="line-height:1.2;text-align: justify;margin-top:12pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3 Components of the application&nbsp;</span></h1><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">There are three main components in the applications each of which is responsible for certain functions:&nbsp;</span></p><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">IB Gateway docker container</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Django web server&nbsp;</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Django custom command (+ Watcher thread)&nbsp;</span></p></li></ul><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Each of these components must be executed as separate processes in Linux. In terms of CLI and Byobu, there must be 3 separate tabs open as shown on the screenshot below.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 1: Linux. Byobu, 3 tabs open</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:328px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXf7ZeoBua7hsC7zERvsAptCAqZkBikG2ZTkmeifiMZRr8m7-6ObNggjzagYALlpN8ylVRByVOTgX9_84E6kq8OEuk9pKUFB9LhLavg8bLCWAENNaGPvBxGRImZt19wNgZer8f8xIG4MkTOVlU40uD-TxJ8?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="328" style="margin-left:0px;margin-top:0px;" /></span></span></p><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1 IB Gateway docker container</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Runs the IB Gateway via Java virtual machine (IB COntroller) and allows the python script to open a connection and execute the IB API methods such as place order, get quote, get status, etc. IB Gateway runs on headless JVRM: </span><a href="https://java.com/en/download/help/linux_x64_install.xml" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://java.com/en/download/help/linux_x64_install.xml</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The downside of such architecture is that IB Gateway can not be executed without a graphical output interface - a monitor. VNC server is used to emulate a graphical interface and solve the issue. The default Linux IB Gateway installation available on the official website () can not be executed via CLI as native services do.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">IBController provides hands-free operation of Interactive Brokers Trader Workstation. It's especially useful for developers of automated trading systems who use IB API. Features include:</span></p><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Automates Trader Workstation (TWS) and IB Gateway (including the FIX mode)</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Completes login dialog with credentials from an .ini file or command line</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Handles dialog boxes which TWS presents during programmatic trading activities</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Keeps TWS running indefinitely by handling TWS time-based exits</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Allows TWS to be terminated at a specified time on a specified day of the week</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Dismisses various dialog messages (eg version updates, daily tips, IB API connections etc)</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Exposes a telnet control protocol to STOP the GUI or ENABLEAPI for IB API client access</span></p></li></ul><br /><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.2 IB Django web server</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Responsible for HHTP requests handling.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Execution string:&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">$ python manage.py runserver</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Expected output:&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 1: Django web server is up and running&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:328px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfKUpkJXFY4KohCEUs5hjGe9Acym8lzw7k4U5uu2nTTtVvwU3ig6CKPhwaabLGnFPdXiFcWzkcsiCEeH7f1bajSroePtxp7IlUlhihEogh92dqa5_ZjtYB__TYObuqDHex49VT6-08EwPpQ7fqlxHE40b4?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="328" style="margin-left:0px;margin-top:0px;" /></span></span></p><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.3 Django custom command&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Performs IB Gateway connection and starts the watcher thread. The watcher thread is started from within the django custom command automatically. The watcher thread can not be started separately.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Execution string:&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">$ python manage.py co</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Expected output:&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 1: Django custom command output&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:328px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdMgymfSTU2oX_Cv4E-e5nzLtWF4yUjtS_f77wAnzsQ4muWvI7k_N0zcms2VRD7dIfUOgMAQo4ty98WXzezEkO2EsohV4KgMF6VGgpXxBwr3ejj6wfaOApxfrVwZO3TuepeUnagiLruH2TdskXrDxD2Ag?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="328" style="margin-left:0px;margin-top:0px;" /></span></span></p><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.4 Watcher thread&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This thread is an endless loop which is responsible for watching the signals table in the database. Once a new signal is placed, the watcher picks it up and execute it via IB API.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Execution string:</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">none</span></p><h1 dir="ltr" style="line-height:1.2;text-align: justify;margin-top:12pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4 Usage cases</span></h1><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.1 Create Putty shortcut and perform a connection&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Install putty. Create a shortcut on the desktop. Rename it and use the following string:&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&quot;C:\Program Files\PuTTY\putty.exe&quot; -load &quot;dacoders&quot; root@104.207.xxx.xxx -pw YourPassword&nbsp;&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Where 104.207.xxx.xxx - is your ip address, YourPassword - your root password which can be found in your vultr account.&nbsp;</span></p><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 1: Server information</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:383px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdmumit5zi4LLq5Z5RUQnTqJcYgnc1o8HX969dRTd3-UhPy47REgxj6GTTHnyCbnGuDVosqQbkRAh7Mx3Tey44mo0WrgPPOuTYnOlZaPoA505k_q8uXz99_knLOpVqIygsu723R51-b23d5bTf42IQ8ngA?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="383" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 2: Putty shortcut</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:396px;height:446px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcfLwnxTIo2FkTI7Cb_eiZ7Xv3jh6LJ3AP6BfRsAi6y6W_3jMU8ztDr7VdANS2ZwRvLs8sC89hwr9s80OeTvL4VEZYS9Yg9l2rJJrjzq9yawV0-sc1tnP9O0oT0iu3uHOWOLb53ivWWnBxeHh-BZTQsLXw?key=JYihXQBa1l5IUUbTBwsxqQ" width="396" height="446" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Once the connection is open, you should see the screen as shown below.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Linux logon screen&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:327px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcc-4zN6t_CdQS2zMTFyu7K26XUwjaNrKlvYqeTbqndvIYw0AyaGCbYisOu-ZDMF9m7NzxvMBy2T09_m4M0LeaUBmq_YeeKeTqwkDchl952hEDH6Mtodd00IIFSR9SXfhDkJi9Xr44oKPNRoM7F17OXM8U?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="327" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.1 VNC connection&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:427px;height:299px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe7bRckkuA9H0OgPei9OO-mjesiConwJUBmBj7bjaXFVXXlskJEYAbZT1Zq9PsrDFwQ3HmFLjwMBV8sfCF8xmihipsKsyRacIWwV_YKa4JvP_8NwCMOBRX4dK1IwSFpw8D2JD3kuPJhsNIm6Ksj5iCyTA?key=JYihXQBa1l5IUUbTBwsxqQ" width="427" height="299" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:285px;height:150px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcz7QId32KlQ1U37i2tgqTBi0T7TGqYToKy_dgZRMjD_a7kcDbhrV85aAmTv7kBXCkKwYfkP338_xSx7QdKb1fGBXUjnmQ6MWPO6y__xYNRD7jkYUWL9CpNf7p7kS-Lg5mjof2ULtKB5hK-8TPda9nV1LE?key=JYihXQBa1l5IUUbTBwsxqQ" width="285" height="150" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:455px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfA6HBsn7ndiexlqg2RtIfpy3MXoABRqH2EOXxNhM1sGYPHoycp8vGCyk_mZYTbgOHwo5I1_DMb2unsB0bn_iKA2RMGk5kvzQTmu7VIYlLIH54QgcgDGFVpaklb82nKz4gZoBM7j9YwjdCg1H75CXMsYg?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="455" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:487px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXd5CMuQh62gzYGl18XjBTPrABWR1bSVPrCAWCz0kGzJVZziRmdOf1dU5rDuxzN2uCUc5kEzbB8aejs_xBQ3AkDWp3iBBcvoPKefrf90Xhog-7Lrewy8t8uroS9ZR95WqwldRSVoKJ_wCxxOEpIsjRJFwQ?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="487" style="margin-left:0px;margin-top:0px;" /></span></span></p><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:259px;height:135px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdH_b6ynL2pogVRZ8-wCu-7W0kltTbuwqYUzKCUxksKL1TuBxCPYfdJ4vbBTqy48ZBYpPALiGBiGwatLHofThQZxt-CBbxWSJUKHRfO9azQLkkicw5xOJnUhoY_ZcJ4DyH0llXFJsTZSh6Bn_wq7mCbCEk?key=JYihXQBa1l5IUUbTBwsxqQ" width="259" height="135" style="margin-left:0px;margin-top:0px;" /></span></span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Docker container is not running or the access is closed. Needs to be manually restarted.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">If you need to change the default VNC connection port. Edit docker-compose.yml</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:431px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXd2XFq7Kzlm8EbT-VKQCu-9rr-rZbgHhC-t4JquaDust2ywVLky0jii-WGTdWMG67Ji6LzKNOB8hktsR9J-5uBa1wm-caX6RmMrP07CYVlSgG4XUKF4IUJrUcDZCM6c8r0WN9H6Bk2HPXWFv51B1lq3AqY?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="431" style="margin-left:0px;margin-top:0px;" /></span></span></p><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.2 Activate virtual env and run Django test command&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In order to run the django project, two virtual environments must be activated in the following sequence:&nbsp;</span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Tmsenv</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Mysqlenv&nbsp;</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">How to activate virtual environments:&nbsp;</span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Navigate to /var/www/tms</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Tms path</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:144px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe_UK_5KjFESkJVt_elhNEExhSw0PsIs8euzf9WvfS71c_9Ao8GkuKiPdLRjeRJqL4JVlftgI812pB3WpsSvT-7Ntrvvt_RWI7sQyIOy2VpQjOJTjbRmmT7qjhOeQJi4TAJfZCrc0-ZxThpMPOVM1cfuw?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="144" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Run $ source tmsenv/bin/activate - in the left down corner you will see (emsenv)</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Tms virtualenv activated</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:229px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXd_Bw_KDr3AURBLVX4iPYW5oLJ9vAabnBTWZmiAhabriWPOYLHMsZByJCSjfNB3O4LAlqWuk8T13BIP8g0pS_53pLikEGZYXSG9krgYZwbq3N1LmIS5Mzp6GF0TOX-bL-mK4c0iE1B0miwzetV4wkpKC-k?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="229" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="3"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Then run $ source mysql/bin/activate or $ cd mysql $ source bin/activate - then in the left down corner you will see (mysql)&nbsp;</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Mysql virtualenv activated</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:229px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXePBDl7kC53fNJYByIEtKphCDwj8oMXFQ9pNwING6n1LV_OOuHMS6QkKTVTNL_9KvTUU_F6GdhYAPYXFtHno0njtmf0nIxtLdYQD1hcAYh3PQ5iXxbbiHt-wQS6OKQqx1qVPIuZtgw-_QkyXZCr_EwcCOg?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="229" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="4"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Then go to /var/www/tms/tms and run $ python manage.py&nbsp;</span></p></li></ol><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Python manage command test execution</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:283px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe7HRDqgT9Mq4qz8wnoWdsr0-e_LwDrYK28xIbrI6OCBvnraXEPwN650Ay9Gof55L7kEklU_4hkTUTaprw3C5HqqFPD94MEsPbQ_TLYpg1zhIIsj46_9tKbop8Pwt8l7gfrZD0_-jclwIKDGJwpnniTcuo?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="283" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Once the correct output is received, it means that the django project is ready to execute further actions and MySql server is up and running as well. You can proceed to Run Django web server step now.&nbsp;&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In case when no virtual environment has been activated, the following fail output will be shown in the console.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Python manage command execution error</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:283px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdx0jvXTNYIkVEdy7pvrJYOPAMjtA1aXMJy5oAYgmbKejvyM3b8-pYBaEonVZ2loA3v69iuuswSt3MJDo0cKh5jz5pUb1NfSBipcsLdbmggEpKMroNJekMavJSbMEh4qD9sQyK_Q1C_Nu_Z-i6mbpWhdg?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="283" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.2 Run Django (web server)</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Execution string:</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">$ python manage.py runserver&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Expected output:&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Django web server up and running</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:303px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdCXMykkQV8a3jKU2GG82PC_BLXzivbnzlN6CTxk8PrPH563rOJwy7FOffjd5Q6taP4yyP5leXCZDDzuAT1wYGSUFnXCpLkWbg3ZAnDVzSyfhztMFcqPJhdhe2BBdjIVSPauL3ttdM6suLY5XamT_nX4Q?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="303" style="margin-left:0px;margin-top:0px;" /></span></span></p><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.2 Login to Django administration account&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Once django is running, you can access it in the browser. Now the part of the application responsible for HHTP requests handling is up and running.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Navigate to: </span><a href="http://104.207.128.112:9596/admin" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">http://xxx.xxx.xxx.xxx:9596/admin</span></a></p><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Django administration default login form</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:504px;height:382px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeDbHwl82ZhjRB5Kcb74iNtoha14-fxjE8wo7EbZ4OhuEXrswd7Wi0cZzSII6xxO0VoCieDFRHFKBPE81kOAkWZYqvPW7wsMWftMgNnvDxYoSAQECVYZzJ_gDJ-BqK8bBY9QiEBKyeIZQ_23DAcV-liQlo?key=JYihXQBa1l5IUUbTBwsxqQ" width="504" height="382" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Django default administrator interface&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:429px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXchoCejxtB_wdN2tQgik_sTJduaPwavvBVAi242BhzqW2c5dEVVwkuDmSrz80JmBbCfCFW4duoIzSk9YfhF5kgseYUxAgXAyn7fOYmu4iWRtHkx4WQtcCaEcGlC3fg8lrMs7t0ZkPQQNp4UDFUgN-TYUA?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="429" style="margin-left:0px;margin-top:0px;" /></span></span></p><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.2 IB Gateway docker container initial start</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">$ git clone https://github.com/mvberg/ib-gateway-docker</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">$ cd ib-gateway-docker</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">$ docker build .</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">$ docker-compose up</span></p><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: IB Gateway docker container up and running / success output</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:360px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXco7BJ9fouP8zPbsJtpy0CT1fT_npbFRf1jSBHfAYl_rNH_io3nuajobIoX0PVxWprpk5qwCpSCAeFbsVwJvVZGfNvbc7O_kluYqlMtpCnH73CyIqgVg4cD5BxoSas9aQvivXp81p-8u-E2NlEZNBY0ow?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="360" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.2 Restart IB Gateway docker container</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Once in a while the container needs to be restarted. There are at least two cases when the container requires manual stop / restart:&nbsp;</span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Session expiration (once a week, on Mondays)</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Blocked Tight VNC access (the container is working but it is impossible to access it via Tight VNC)</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Actions:</span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Navigate to docker tab. Use alt + left arrow, alt + right arrow. Arrows - on keyboard. Press ctrl+c. Make sure that you are located in the correct tab!&nbsp;</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Docker tab</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:317px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdRDdxroZpy0ZdncVP2k1uznOnnsfvcqsnSH0E7CK5EHYotw3pF1FFFXoqqdpvv5-Pefc7N4XPQN08RBav5MW54CaGNOuevgwYCjInFBYH57o7qHa0T7thB-s0gNEkRNzkuNkmohB6jj3JzHNW3kX6o2Q?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="317" style="margin-left:0px;margin-top:0px;" /></span></span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Press up arrow the keyboard. $ docker-compose up</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Wait until you see the correct output. Forking …</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: IB Gateway docker container up and running / success output</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:360px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXco7BJ9fouP8zPbsJtpy0CT1fT_npbFRf1jSBHfAYl_rNH_io3nuajobIoX0PVxWprpk5qwCpSCAeFbsVwJvVZGfNvbc7O_kluYqlMtpCnH73CyIqgVg4cD5BxoSas9aQvivXp81p-8u-E2NlEZNBY0ow?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="360" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In case of an error while restarting the container, the container must be removed and started manually.</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Actions:&nbsp;</span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Stop the container. Press ctrl+c</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Show the list of docker containers $ docker ps -a</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Show the list of docker containers</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:279px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdbwSeyQidpzUCGEDMQOEW7Mooaut4hebSnA567A6ynv9uUPuH8BOVf8ovetiyLrtVB04kuju1eWsRfwRaCUWvzfmmGXR_KLpQGeVJymBMupK_YPN0OBDfq9047K7obI8pd_vUSU0QJj4n_RnreNUx1Lj4?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="279" style="margin-left:0px;margin-top:0px;" /></span></span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="3"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Copy ID</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Kill the container $ docker rm d4d327529a8c&nbsp;</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Docker container killed successfully&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:148px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdWTtlDZlaF8nWDri10UQLT1a2Sss4TynxkQkli03KaDvpVaza_nRZ3mW1rqoaP-sn8Bvk0RL9KClQRLFAjPOMttnZYTXalohHRwfokgNsbdvJZrh4k6KykZPnZnbhWx9gE3SK9LzzAkc9WVH5eS71Nw50?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="148" style="margin-left:0px;margin-top:0px;" /></span></span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="5"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Show the list of containers, make sure that it is empty $ docker ps -a</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: The list of containers - none</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:149px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdmSn42D3qutUSvY_QjBwjijCHd1pBkJBJY0QBhZQhgM5zWqlYW-MixNGS5iwHBSMRN-ntOP9JZmjeJRBsTrHymUvuIVCp6PpI4HiIxVkOre1gRq2YXdYsC4rx63AH7FKPmqHMvdTJ-bK2MAKaZqeWxpG8?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="149" style="margin-left:0px;margin-top:0px;" /></span></span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="6"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Start the container $ docker compose-up</span></p></li></ol><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: IB Gateway docker container up and running / success output</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:360px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXco7BJ9fouP8zPbsJtpy0CT1fT_npbFRf1jSBHfAYl_rNH_io3nuajobIoX0PVxWprpk5qwCpSCAeFbsVwJvVZGfNvbc7O_kluYqlMtpCnH73CyIqgVg4cD5BxoSas9aQvivXp81p-8u-E2NlEZNBY0ow?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="360" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.2 Main script Signals table truncate&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Before that main script is restarted, make sure that the SIgnas table is empty and do not contain records in it. Signals table must always be truncated when the main script is restarted.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Actions:&nbsp;</span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Navigate to </span><a href="http://104.207.128.112:9596/admin/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">http://104.xxx.xxx.xxx:9596/admin/</span></a></p></li><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Login to the django administration interface&nbsp;</span></p></li></ol><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Django default administrator interface&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:389px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXc2lQ9Fb-lKHiGbKvXsB_FBwAOdfUZf32Z0P-iYUnQQuXI-X0lkdWPiUQHJdcZwK114ssWheNZKn-Xp7Sj-HlOuynX1cFpYADxM94qFmvUPAl_k1uD5T2DOERQEV3oSM_VhOvAskRsEO3lrY4-_a-D2HnE?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="389" style="margin-left:0px;margin-top:0px;" /></span></span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="3"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Go to Signals&nbsp;</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Select all records, click deleted&nbsp;</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Django default administrator interface. Signals table</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:389px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXd7PC51VuFoHtaCaUTwxCK3x99n957Aj0JB6tIAX97a00u-Y09vuvXynLTrRg_O1Dv-e5zveOG9JGhpW2RlBGlKEE3x3DRV_DabCH7tvPhj5_oCSN9pCnaM5sYMEOd_rwD4P17z0c6Es6hAA_vfyA9bKJw?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="389" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:13.999999999999998pt;font-family:'Proxima Nova',sans-serif;color:#38761d;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4.2 Main script restart&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">After the docker container is restarted, the main script must be manually restarted as well.&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Actions:&nbsp;</span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Truncate SIgnals table</span></p></li><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Stop the current script. Press: ctrl+c. Make sure that you are located in the correct tab!&nbsp;</span></p></li></ol><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image 3: Main script tab. Ctrl+c interruption&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:320px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdDgFl2OP2LZHo3X4BrbDt4pid1T-dIyTJSpZqd7K9XWDhNhqViTnJKTWiLVUZoonVIwtubxUp3n5-fs3rZJOdNiJTeGYOTWzTcbz1tNolQceLxNZ0jsh__3d6yUmXUxzl_cn4oODt1_cpSEt9vOpd7pzU?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="320" style="margin-left:0px;margin-top:0px;" /></span></span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="3"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Press Up arrow on the keyboard. $ python manage.py co</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">After the main script is restarted, the IB Gateway will indicate that the client API acconection is exposed.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">*** API Client connection green status here ***&nbsp;</span></p><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:492px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfm-MO1m9WweoTkIHBuYZtrQcbiAOmzaUiQlnUvCrpkcjpYrnuyafJ0ryabpniu0MjZbJuVACs5qwxsWcLrMkF_fpwyVr4jLGq12k3TlKK7XtW53kQ0cosi2tmG0Vst68uqnH3COJmTjZGGYTE7QwyjXHw?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="492" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Correct output when the main script successfully connected to the IB Gateway in the docker container</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:168px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXehj1oDNyWNrV5DcGF4SJChV9byjvnaEsEZ-aD-eZCuYiC_XxdlQKx3WMcBgeLIkM5VP0iJY9j0ma-GIBKkspcN9b9RPWSyl8Kjof3K4dxGIPZ579ytRHZi5wnLhi4b65MJQAz3PF7fK6tdeDkdTyzffFY?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="168" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Then you will see: API client, 1 connected</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:496px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeAdNmriNRA8aAp4iFfgY9YCPooNV_HPrPPnv_mOUXih-GsrMjlyNI_i5b7vg6t40358DX7MvGzYOdL5hJnCkOKB7DU4lpOB9QUseifftnyzqLvYSmwzaVUB4GTRdHOxUfl3dVLwAoXaLazFinbpyo3Bec?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="496" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">4/20/2020</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">New features and enhancements&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The idea: add the ability to the application to place limit orders. Limit order cancel and ticker balance inquiry will be needed as well. A simple limit order will be used, the list of all Interactive brokers orders and algos can be found here: </span><a href="https://www.interactivebrokers.com/en/index.php?f=4985" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://www.interactivebrokers.com/en/index.php?f=4985</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p><br /><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Place limit order. Sample URL parameters: </span><a href="http://104.207.128.112:9596/placeorder/limit/nyse/ibm/usd/1000/buy/520" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">/placeorder/limit/nyse/ibm/usd/1000/buy/520</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Where: action / order type (market or limit) / exchange / stock ticker / currency / volume / direction / price.&nbsp;</span></p></li></ol><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Preconditions: only one limit order can be placed at a time. Not more than one limit order allowed for a ticker.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Steps of execution:&nbsp;</span></p><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 36pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">A URL is executed</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 36pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Get all limit orders for the ticker specified in URL&nbsp;</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 36pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">If NO limit orders on the specified ticker: place a limit order, return the response&nbsp;</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 36pt;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">If there are previously placed limit orders for the specified ticker: place no orders, return an error as the response&nbsp;</span></p></li></ul><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="2"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Get balance on ticker. Sample URL </span><a href="http://104.207.128.112:9596/placeorder/limit/nyse/ibm/usd/1000/buy/520" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">/tickerbalance/nyse/ibm/usd</span></a></p></li></ol><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Returns an integer value if success, otherwise - none.</span></p><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;" start="3"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Cancel all limit orders on ticker. Sample URL </span><a href="http://104.207.128.112:9596/placeorder/limit/nyse/ibm/usd/1000/buy/520" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">/limitorderscancel/nyse/ibm/usd</span></a></p></li></ol><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Returns: orders canceled if success, otherwise - no limit orders found.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Deployment status and information</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Due to the fact that the other development team was changing the configuration of the server and the application code itself, the current development server will be rolled back to the stable commit of the github repository. The current fork / version of the server will be erased. It is strongly recommended to backup the current version of the app or to move it to another server.&nbsp;</span></p><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">From nextValidID and connection error (Not connected)</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">It&rsquo;s important to receive the next valid id from the TWS server. Demo accounts and in some other cases such an id is not received. It means that you will not be able to place orders or execute other methods. You will be gettin Not connected error. In spite of such error has not been received on the first step. Such behaviour has been confirmed on both - Windows and Linux.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:73px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcmFhyfRiqYQ3iqansZuR0hn1xEk7hKKiuCgUvArQdwOwpwQlJQ10uJA2BfRZlmN4WWaPmTmAY7eqDog5hzQSR_CFHY-VhIzcba-sCHZuj3XVXWi7bCHXBwpMfR_FKMGQe70kdxNBwfUbKOrWJ4UPWtwA?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="73" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Correct output</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:173px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe1X01EHCCK5lRcJbVFueeZUKclqKZ-m6zcMi0uMqYqXgWA6H69quwqj7W-PvfeiNO1-96thVAoP-OMRcuVysqip9mAnF9ntvYSIULSS7qJgnCgMTcHuazIgT2v-TKjxDjaC3OI9_9blhU3S0bA78WdfSs?key=JYihXQBa1l5IUUbTBwsxqQ" width="624" height="173" style="margin-left:0px;margin-top:0px;" /></span></span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>Stock Market AI Trading Botls



Software Requirements 
Specification

V.0.0.7




4/20/2019



Boris B. Voinov, DaCoders











Prepared for Thomas Pedersen
[www.tradeworks.io](https://www.tradeworks.io/)
Copenhagen, Denmark



Revision History

Date
Description
Author
Comments
8/14/2019
Basic initial version
Boris Voinov
To be reviewed 
9/1/2019
Revision 
Boris Voinov
Architecture scheme added
4/20/2020
New set of features
Boris Voinov
New tech requirements added











Document Approval

The following Software Requirements Specification has been accepted and approved by the following:

Signature
Printed Name
Title
Date


Thomas S. Pedersen
CEO
9/1/2019


Boris Voinov
CTO
10/10/2019


Pavel Perminov
Software dev head
10/10/2019

					

Table of Contents

Document Approval	2
Table of Contents	3
1 Introduction	[5](https://docs.google.com/document/d/1DrRT8hK5_CSm0tXZCc2rhK9vVlaQa90PdyZ_pqYatYA/edit#heading=h.7zre2x90ui7l)
2 Purpose	5
3 Disclaimer	5
4 Project Stages	5
5 Terms and definitions	6
6 Technology Stack	7
7 Features and Backlog	8
8 Server Startup and CLI Interface	9
9 API	9
    [9.1](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww) Data Set and Data Set Builders	10
    [9.](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww)2 Data Set and Data Set Builders	10
    [9.](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww)3 Place market order	11
    [9.](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww)4 Get symbol quote	12
10 Order types	14
11 Application components diagram	15
12 Database schema 	15
    12.1[ Data](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww) builder parameters and settings	15
[13.](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.5jkjzaspprt0) Acceptance testing	[1](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.5jkjzaspprt0)6
	

1 Introduction
This software is a stock trading bot based on the service Zapier (https://zapier.com/ ), which provides a great variety of signals of trends that extend beyond the scope of the stock market. The generated signals are delivered to the broker (Interactive Brokers – the largest stock exchange brokerage provider in the US [https://www.interactivebrokers.com](https://www.interactivebrokers.com/en/home.php)) through Python, deployed at the third-party layer – an intermediate server which, in turn, converts Zapier signals to stock exchange orders. 

2 Purpose
The trading bot is used for obtaining pricing data, automated trading, and order execution. Zapier automatically generates signals and triggers with a set of predetermined parameters, such as source type, frequency, etc. The application aims to convert non-classified information (natural text, speech, social media posts, newspaper articles, and so on) into boolean (true or false) data suitable for stock market order execution. Generated signals can be combined with manual user input data, such as stock ticker (AAPL, IBKR, etc), volume, and direction (BUY/SELL). The fields and the values they contain are taken from the FIX 5.0 SP2 specification (https://www.onixs.biz/fix-dictionary/5.0.SP2/tagNum_54.html) are used at the back-end of Zapier’s various neural networks to deliver non-classified information conversion services to end users. Zapier’s back-end and neural networks infrastructure extends beyond the scope of the application as well as Zapier’s other web services and settings. 

3 Disclaimer
The developing application/Bot does not guarantee customers any profits, earnings, or revenue. The customer of the project bears full responsibility to account for risk control, money management, and any potential losses that may occur. The project development team assumes responsibility only for the technical aspect of the project. Anything pertaining to finance, money, and asset management, including, but not limited to, stock market consulting, profit maximization (loss minimization) escapes beyond the scope of this project. 

4 Project Stages
Software specification development v.0.0.1 (MVP)
MVP backend version development (minimum valuable product)
Acceptance testing
Delivery for production (industrial use)
Debugging
Acceptance testing
Transfer of all access credentials
User feedback collection.
Software specification v.0.0.2 development.

5 Terms and Definitions

Table 1: Terms
Term
Definition
IB
A brokerage provider. Its full title is Interactive Brokers. The largest broker in the USA. 
https://www.interactivebrokers.com/
TWS
IB Trader Workstation’s desktop software provides traders,
investors, and institutions a means for trading stock, options, futures, forex, bonds, and funds across over 100 markets worldwide from a single account. 
Online manual: 
https://www.interactivebrokers.com/en/software/tws/twsguide.htm



6 Architecture 
The application is GUI-less, which means that no front-end or browser access module will be developed (it may be developed in future versions beginning with v.0.0.2). Its back-end settings can  be accessed through SHH via Putty-like clients. The username and password required for connection to the IB gateway can be inputted directly at IB gateway, which can be accessed through a visual interface via the TightVNC client. Due to the complexity of Interactive Brokers’ infrastructure, all bots and applications must connect to the middle-man service called IB Gateway, which is only available in the GUI version. It requires Docker to be set up with a JVRM environment container, which the IB gateway Java version can be executed on. The desktop/monitor is emulated through VNC – Virtual Network Computing, which allows consumers to view and operate another computer’s console remotely across the network.
The bot can be accessed either from the Internet or from the local area network. 


6 Technology Stack
Table 1. Features
Feature
Description/URL
Back-end language
Python 3.7
https://www.python.org/ 
Web framework
Django 2.2.4
https://www.djangoproject.com/ 
Front-end framework
VueJS
https://vuejs.org/
Data base
MySQL
https://www.mysql.com/
Virtual network computing
Tight VNC
https://www.tightvnc.com/ 
SSH client
Putty
https://www.chiark.greenend.org.uk/~sgtatham/putty/ 
Hosting OS
Ubuntu Linux 16.04/18.10 LTS
https://ubuntu.com/ 
Docker
https://www.docker.com/
IB-GATEWAY for Docker
IB-GATEWAY-DOCKER
https://github.com/mvberg/ib-gateway-docker
Signal service
https://zapier.com/
Hosting provider



Amazon web services 
https://aws.amazon.com/ 
Brokerage provider
Interactive Brokers
[https://interactivebrokers.com](https://www.interactivebrokers.com/) 
API specification 
Swagger 
https://swagger.io/ 

7 Features and Backlog
Table 1: Features
Feature
Description
Included in version
User login
Linux SSH standard login
MVP
CLI access
Ubuntu linux command line access, tabs management, multi thread process execution
MVP
Run server CLI
Server start/stop feature
MVP
Test trade CLI
Run a test trade with predetermined parameters: ticker, currency, volume, etc.
MVP
Show signals table CLI
A CLI command that outputs the contents of the table to the terminal window
MVP
Bot status URL
A GET call or URL execution which returns the IB connections status, system time, and a predetermined symbol quote  
MVP
GET symbol quote URL
A GET call or URL execution which returns the quote of the requested symbol
MVP
Market order URL
Place a market order via GET call or URL execution in a browser
MVP
Market order parameters in URL
Modify the parameters of a market order in GET URL. This should the user to set the symbol name, quantity, and direction 
MVP
Cancel all orders
Cancel all orders for all symbols
https://interactivebrokers.github.io/tws-api/classIBApi_1_1EClient.html#a66ad7a4820c5be21ebde521d59a50053 
MVP






Place limit order
Place a limit order with predermined parameters
Ver.0.1
Cancel order
Cancel order based on the order’s client ID
https://interactivebrokers.github.io/tws-api/classIBApi_1_1EClient.html#adb0a6963779be4904439fb1f24a8cce8 
Ver.0.1
GUI
Graphical user interface scuffling 
Ver.0.1
User authentication
User authentication. Features and controllers
Ver.0.1
User login form
Username/Login user and admin web form 
Ver.0.1
Web access to signals table
Signal table web component which shows the contents of the table as well as offering filtering and sorting features
Ver.0.1
Market on open order
MOO order
https://www.interactivebrokers.com/en/index.php?f=598 
Ver.0.2
Market on close order
MOC order
https://www.interactivebrokers.com/en/index.php?f=599 
Ver.0.2
Trailing stop order
Trailing stop
https://www.interactivebrokers.com/en/index.php?f=605 
Ver.0.3
Pegged to market order
Pegged to market 
https://www.interactivebrokers.com/en/index.php?f=616 
Ver.0.4
Pegged to stock order
Pegged to stock 
https://www.interactivebrokers.com/en/index.php?f=615 
Ver.0.4
Pegged to primary order
Pegged to primary 
https://www.interactivebrokers.com/en/index.php?f=613 
Ver.0.4
iOS/Android app
Mobile application development (phones/tablets/mobile devices)
Ver.0.5

8 Server Startup and CLI Interface

URL builder and format 
URL samples 
Run Django server 
Supported order types 

9 API
All API methods are GET or POST. GET methods are developed in the MVP version while others will be developed in further versions of the application. 


9.1 API Sample GET method calls
Sample GET method call: 
[http://45.76.210.](http://45.76.210.96/)77/botstatus 
[http://45.76.210.](http://45.76.210.96/)77/placeorder/market/aapl/150/buy 

9.2 Bot Status
Gets the information regarding whether the IB is reachable, all connections are established, and the application is ready to operate. 

GET. /botstatus

Response class (status 200).
Request was successful 

Model: 
Inline Model [
			Inline Model 1
]
Inline Model 1 {
ibTime(int),
ibConnectionStatus(string),
botStatus(string)

}

Example value: 
[
  {
    “ibTime”: 7894567885
    “ibConnectionStatus”: “connected”,
    botStatus(string): “connected”
  }
]


Table 2. Response messages
HHTP status code
Reason
Response model
Headers
400
Parameter error
Model: 
Error { error (inline_model) } inline_model { message (string, optional), name (string, optional) }
Example value: 
{ "error": { "message": "string", "name": "string" } }


401
Unauthorized


403
Access denied


404
Not found




9.3 Place market order 
Places a market order. Additional information can be found on the IB reference table: https://www.interactivebrokers.com/en/index.php?f=602 

GET. /placeorder/market/aapl/150/buy

Response class (status 200).
Request was successful 

Model: 
Inline Model [
			Inline Model 1
]
Inline Model 1 {
			timestamp(int),
order_type(string),
symbol (number),
quantity (string),
direction (number),
status(string),
price(double),
orderId(string)
}

Example value: 
[
  {
    “timestamp”: 4223344551
    "orderType": "market",
    "symbol": “aapl”,
    "quantity": 150,
    "direction": “buy”,
    “status”: “filled”,
    “Price”: 268.22,
    “orderId”: 345666545
  }
]

Table 2: Parameter reference table
Param
Value
Description
Param type
Param data type
order_type
market
One of IB’s order types
query
string
symbol
AAPL
Stock, futures, pair, or any of IB’s other tickers used in the order
query
string
quantity
150
The volume of the order
query
int
direction
buy, sell
Long or short
query
string



Table 2: Response Messages
HHTP status code
Reason
Response model
Headers
400
Parameter error
Model: 
Error { error (inline_model) } inline_model { message (string, optional), name (string, optional) }
Example value: 
{ "error": { "message": "string", "name": "string" } }


401
Unauthorized


403
Access denied


404
Not found




9.4 Get Symbol Quote
Gets the last trade price and time (if necessary)
Generic tick #223 
https://interactivebrokers.github.io/tws-api/classIBApi_1_1EClient.html#a7a19258a3a2087c07c1c57b93f659b63 

GET. /getquote/symbol

Response class (status 200).
Request was successful 

Model: 
Inline Model [
			Inline Model 1
]
Inline Model 1 {
symbol(string)
}

Example value: 
[
  {
    “timestamp”: “timestamp”
    "symbol": “aapl”,
			    “quote”: “267.33
  }
]

Table 2: Parameter Reference Table 
Param
Value
Description
Param type
Param data type
symbol
aapl
One of IB’s available instrument tickers
query
string



Table 2: Response Messages
HHTP status code
Reason
Response Model
Headers
400
Parameter error
Model: 
Error { error (inline_model) } inline_model { message (string, optional), name (string, optional) }
Example value: 
{ "error": { "message": "string", "name": "string" } }


401
Unauthorized


403
Access denied


404
Not found




9.5 Get Cancel All Orders
GET. /cancelallorders
10 Order Types 
This is the list of orders to be developed in the application. As for the sequence in which orders will be delivered, that is determined in the current project’s backlog. The list of available IB orders can be found at: https://interactivebrokers.github.io/tws-api/basic_orders.html  

Table 2: Order Types
Order Type
Description
Market
A Market order is an order to buy or sell at the market bid or offer price. A market order may increase the likelihood of a fill along with the execution speed, but, unlike a Limit order, a Market order offers no price protection and may fill at a price far lower/higher than the currently displayed bid/ask.
https://www.interactivebrokers.com/en/index.php?f=602 
Limit
A Limit order is an order to buy or sell at a specified price or better. The Limit order ensures that if the order fills it will not fill at a price less favorable than your limit price, but it does not guarantee a fill. 
https://www.interactivebrokers.com/en/index.php?f=593 
Market-On-Open
A Market-On-Open (MOO) Order combines a market order with the OPG time in effect to create an order that is automatically submitted at the market's open and fills at the market price.

IB may simulate market orders on exchanges. Click here for more details on the handling of market orders using simulated orders.
Nasdaq MOO (and LOO) orders must be submitted before 9:28 ET.
Options Orders: MOO orders for options must be directed to an exchange. The OPG time in effect for directed options orders will only be available in the event that you select a routing destination that supports that particular order type, for example CBOE, CBOE2, or MIAX.
Certain option functions for MOO orders may not be available in the PaperTrader.
https://www.interactivebrokers.com/en/index.php?f=598 





11 Application Components Diagram 

Image 1: Components Diagram

12 Database Schema 
12.1 Dataset Builder Parameters and Settings 

Table 2. DB Builder Parameters
Property
Type
Sample Value
Description
id
int
5
Dataset id, assigned automatically.
signal_date
date
dd/mm/YY
The date of the generated signal
signal_url
string
xx.xx.xx.xx/AAPl/1/SELL
The URL used in the generated signal
symbol
string
AAPL
Symbol ticker accordingly to IB trading specification
volume
int
150
Quantity of instrument in the order
direction
string
buy
Long or short
order_place_date
date
YYYY-MM-DD
The date of the placed order
order_type
string
market
IB order type
order_id
Int 
55443377
Unique identificator of the placed order returned by IB
order_place_response
string
-
Array of data or textual information in the case of an error
order_execution_response
string
-
Array of data or textual information in the case of an error
order_execution_price
double
234.33
Execution price returned in the response









 13 Acceptance Testing


Table 3: Tests
Test #id
Description
Execution Steps
Expected Result
Pass /Fail
001
SSH access/login
Open putty (SSH client must be previously configured accordingly to the AWS manual). Double click on putty.exe
Click open 
Type login/password


Login successful 
Linux CLI prompt shown in the terminal window
passed
002
Start the server
1.  Navigate to var/www/tms
2. Run $python manage.py runserver
The following response displayed in the terminal window: “Watching for file changes with StatReloader
Performing system checks…”

System check identifies no issues (0 silenced).
August 21, 2019 - 01:37:12
Django version 2.2.4, using the settings 'mysite.settings'
Development server launching at http://127.0.0.1:8000/
The server quit with CTRL-BREAK.


passed
003
Stop the server
Precc Ctrl+C
Server stops
Default command prompt shown $
Passed
004
Test trade execution
Navigate to var/www/tms
Run $python manage.py testtrade:execute AAPL 1 BUY
Success message returned
A market order is placed and filled
The order is shown in TWS
The order has the status FILLED
APPL balance = 1
Passed
005
 
Place market BUY order


Open Chrome browser
Navigate to xx.xx.xx.xx/AAPl/1/BUY
Press enter
Success response message given: “Order filled. Qty=1, price=276, AAPL balance=0, orderId=22334455”
A market order is placed and filled
The order is shown in TWS
The order has the status FILLED
APPL balance = 1
Passed
006
Place market sell order
Open Chrome browser
Navigate to xx.xx.xx.xx/AAPl/1/SELL
Press enter
Success response message given: “Order filled. Qty=1, price=276, AAPL balance=0, orderId=22334455”
A market order is placed and filled
The order is shown in TWS
The order has the status FILLED
APPL balance = 0
Passed
007
Cancel all orders
Open Chrome browser
Navigate to xx.xx.xx.xx/cancelall
Success response: “All orders canceled. Current time.”
All active orders canceled. 
Passed
008
Get symbol quote
Open Chrome browser
Navigate to xx.xx.xx.xx/getquote/AAPL
Success response: a requested symbol quote and current exchange time is returned.
Passed






















Stock Market AI Trading Bot



Administrator manual


V.0.0.1




11/4/2019



Boris B. Voinov, DaCoders











Prepared for Thomas Pedersen
[www.tradeworks.io](https://www.tradeworks.io/)
Copenhagen, Denmark
Table of Contents

Document Approval	2
Table of Contents	3
1 Introduction	[5](https://docs.google.com/document/d/1DrRT8hK5_CSm0tXZCc2rhK9vVlaQa90PdyZ_pqYatYA/edit#heading=h.7zre2x90ui7l)
2 Purpose	5
3 Disclaimer	5
4 Project Stages	5
5 Terms and definitions	6
6 Technology Stack	7
7 Features and Backlog	8
8 Server Startup and CLI Interface	9
9 API	9
    [9.1](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww) Data Set and Data Set Builders	10
    [9.](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww)2 Data Set and Data Set Builders	10
    [9.](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww)3 Place market order	11
    [9.](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww)4 Get symbol quote	12
10 Order types	14
11 Application components diagram	15
12 Database schema 	15
    12.1[ Data](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.if846wnhw7ww) builder parameters and settings	15
[13.](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.5jkjzaspprt0) Acceptance testing	[1](https://docs.google.com/document/d/1Tz6hPy3GMafHVtbhlcVooQwubaP0n1jeyEQCM9qoA7U/edit#heading=h.5jkjzaspprt0)6
	

1 Introduction
The administrator's manual explains how to maintain the application and solve common problem cases like VNC connection issues, docker container restart, etc. The administrator must have skills and knowledge in order to use the CLI, connect to the remote server via SSH and perform other activities. 

2 Terms and Definitions
Table 1. Features
Feature
Description/URL
VNC connection
https://www.tightvnc.com/download.php
A type of connection, using which, the virtual graphical interface of the docker container is accessed. 
SSH client
Putty
https://www.chiark.greenend.org.uk/~sgtatham/putty/ 
Byobu
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-byobu-for-terminal-management-on-ubuntu-16-04
Byobu is an enhancement for the GNU Screen terminal used with the Linux computer operating system that can be used to provide on-screen notification or status, and tabbed multi-window management.
Hosting OS
Ubuntu Linux 16.04/18.10 LTS
https://ubuntu.com/ 
Hosting provider
https://www.vultr.com/ 
Docker container
IB-GATEWAY-DOCKER
https://github.com/mvberg/ib-gateway-docker
IB Controller
https://github.com/ib-controller/ib-controller/ 
Web framework
Django 
https://www.djangoproject.com/
Django web server
A web server responsible for API http requests handling
Main script 
Django custom command responsible for database pasing
Virtual ENV
Virtual environment used for django project and MYSQL server execution. 
Virtualenv is a tool to create isolated Python environments. virtualenv creates a folder which contains all the necessary executables to use the packages that a Python project would need.
https://docs.python-guide.org/dev/virtualenvs/ 
https://pypi.org/project/virtualenv/ 
Interactive brokers API reference guide
http://interactivebrokers.github.io/tws-api/


3 Components of the application 
There are three main components in the applications each of which is responsible for certain functions: 
IB Gateway docker container
Django web server 
Django custom command (+ Watcher thread) 

Each of these components must be executed as separate processes in Linux. In terms of CLI and Byobu, there must be 3 separate tabs open as shown on the screenshot below. 

Image 1: Linux. Byobu, 3 tabs open

3.1 IB Gateway docker container
Runs the IB Gateway via Java virtual machine (IB COntroller) and allows the python script to open a connection and execute the IB API methods such as place order, get quote, get status, etc. IB Gateway runs on headless JVRM: https://java.com/en/download/help/linux_x64_install.xml 
The downside of such architecture is that IB Gateway can not be executed without a graphical output interface - a monitor. VNC server is used to emulate a graphical interface and solve the issue. The default Linux IB Gateway installation available on the official website () can not be executed via CLI as native services do. 

IBController provides hands-free operation of Interactive Brokers Trader Workstation. It's especially useful for developers of automated trading systems who use IB API. Features include:
Automates Trader Workstation (TWS) and IB Gateway (including the FIX mode)
Completes login dialog with credentials from an .ini file or command line
Handles dialog boxes which TWS presents during programmatic trading activities
Keeps TWS running indefinitely by handling TWS time-based exits
Allows TWS to be terminated at a specified time on a specified day of the week
Dismisses various dialog messages (eg version updates, daily tips, IB API connections etc)
Exposes a telnet control protocol to STOP the GUI or ENABLEAPI for IB API client access

3.2 IB Django web server
Responsible for HHTP requests handling. 

Execution string: 
$ python manage.py runserver

Expected output: 
Image 1: Django web server is up and running 

3.3 Django custom command 
Performs IB Gateway connection and starts the watcher thread. The watcher thread is started from within the django custom command automatically. The watcher thread can not be started separately. 

Execution string: 
$ python manage.py co

Expected output: 
Image 1: Django custom command output 

3.4 Watcher thread 
This thread is an endless loop which is responsible for watching the signals table in the database. Once a new signal is placed, the watcher picks it up and execute it via IB API. 

Execution string:
none
4 Usage cases
4.1 Create Putty shortcut and perform a connection 
Install putty. Create a shortcut on the desktop. Rename it and use the following string: 
"C:\Program Files\PuTTY\putty.exe" -load "dacoders" root@104.207.xxx.xxx -pw YourPassword  

Where 104.207.xxx.xxx - is your ip address, YourPassword - your root password which can be found in your vultr account. 








Image 1: Server information


Image 2: Putty shortcut










Once the connection is open, you should see the screen as shown below. 

Image 3: Linux logon screen 


4.1 VNC connection 








Docker container is not running or the access is closed. Needs to be manually restarted. 

If you need to change the default VNC connection port. Edit docker-compose.yml

4.2 Activate virtual env and run Django test command 
In order to run the django project, two virtual environments must be activated in the following sequence: 
Tmsenv
Mysqlenv 

How to activate virtual environments: 
Navigate to /var/www/tms

Image 3: Tms path



Run $ source tmsenv/bin/activate - in the left down corner you will see (emsenv)

Image 3: Tms virtualenv activated


Then run $ source mysql/bin/activate or $ cd mysql $ source bin/activate - then in the left down corner you will see (mysql) 

Image 3: Mysql virtualenv activated


Then go to /var/www/tms/tms and run $ python manage.py 









Image 3: Python manage command test execution


Once the correct output is received, it means that the django project is ready to execute further actions and MySql server is up and running as well. You can proceed to Run Django web server step now.  

In case when no virtual environment has been activated, the following fail output will be shown in the console. 

Image 3: Python manage command execution error


4.2 Run Django (web server)
Execution string:
$ python manage.py runserver 

Expected output: 

Image 3: Django web server up and running

4.2 Login to Django administration account 
Once django is running, you can access it in the browser. Now the part of the application responsible for HHTP requests handling is up and running. 

Navigate to: [http://xxx.xxx.xxx.xxx:9596/admin](http://104.207.128.112:9596/admin)











Image 3: Django administration default login form























Image 3: Django default administrator interface 

4.2 IB Gateway docker container initial start
$ git clone https://github.com/mvberg/ib-gateway-docker
$ cd ib-gateway-docker
$ docker build .
$ docker-compose up













Image 3: IB Gateway docker container up and running / success output


4.2 Restart IB Gateway docker container
Once in a while the container needs to be restarted. There are at least two cases when the container requires manual stop / restart: 
Session expiration (once a week, on Mondays)
Blocked Tight VNC access (the container is working but it is impossible to access it via Tight VNC)

Actions:
Navigate to docker tab. Use alt + left arrow, alt + right arrow. Arrows - on keyboard. Press ctrl+c. Make sure that you are located in the correct tab! 

Image 3: Docker tab

Press up arrow the keyboard. $ docker-compose up
Wait until you see the correct output. Forking …

Image 3: IB Gateway docker container up and running / success output



In case of an error while restarting the container, the container must be removed and started manually.
Actions: 
Stop the container. Press ctrl+c
Show the list of docker containers $ docker ps -a

Image 3: Show the list of docker containers

Copy ID
Kill the container $ docker rm d4d327529a8c 

Image 3: Docker container killed successfully 

Show the list of containers, make sure that it is empty $ docker ps -a

Image 3: The list of containers - none

Start the container $ docker compose-up
Image 3: IB Gateway docker container up and running / success output


4.2 Main script Signals table truncate 
Before that main script is restarted, make sure that the SIgnas table is empty and do not contain records in it. Signals table must always be truncated when the main script is restarted. 

Actions: 
Navigate to [http://104.xxx.xxx.xxx:9596/admin/](http://104.207.128.112:9596/admin/)
Login to the django administration interface 






Image 3: Django default administrator interface 

Go to Signals 
Select all records, click deleted 

Image 3: Django default administrator interface. Signals table


4.2 Main script restart 
After the docker container is restarted, the main script must be manually restarted as well. 
Actions: 
Truncate SIgnals table
Stop the current script. Press: ctrl+c. Make sure that you are located in the correct tab! 
















Image 3: Main script tab. Ctrl+c interruption 

Press Up arrow on the keyboard. $ python manage.py co

After the main script is restarted, the IB Gateway will indicate that the client API acconection is exposed. 

*** API Client connection green status here *** 





































Correct output when the main script successfully connected to the IB Gateway in the docker container



Then you will see: API client, 1 connected





4/20/2020
New features and enhancements 

The idea: add the ability to the application to place limit orders. Limit order cancel and ticker balance inquiry will be needed as well. A simple limit order will be used, the list of all Interactive brokers orders and algos can be found here: https://www.interactivebrokers.com/en/index.php?f=4985 

Place limit order. Sample URL parameters: [/placeorder/limit/nyse/ibm/usd/1000/buy/520](http://104.207.128.112:9596/placeorder/limit/nyse/ibm/usd/1000/buy/520)
Where: action / order type (market or limit) / exchange / stock ticker / currency / volume / direction / price. 

Preconditions: only one limit order can be placed at a time. Not more than one limit order allowed for a ticker. 

Steps of execution: 
A URL is executed
Get all limit orders for the ticker specified in URL 
If NO limit orders on the specified ticker: place a limit order, return the response 
If there are previously placed limit orders for the specified ticker: place no orders, return an error as the response 
Get balance on ticker. Sample URL [/tickerbalance/nyse/ibm/usd](http://104.207.128.112:9596/placeorder/limit/nyse/ibm/usd/1000/buy/520)
Returns an integer value if success, otherwise - none.
Cancel all limit orders on ticker. Sample URL [/limitorderscancel/nyse/ibm/usd](http://104.207.128.112:9596/placeorder/limit/nyse/ibm/usd/1000/buy/520)
Returns: orders canceled if success, otherwise - no limit orders found. 

Deployment status and information

Due to the fact that the other development team was changing the configuration of the server and the application code itself, the current development server will be rolled back to the stable commit of the github repository. The current fork / version of the server will be erased. It is strongly recommended to backup the current version of the app or to move it to another server. 


From nextValidID and connection error (Not connected)

It’s important to receive the next valid id from the TWS server. Demo accounts and in some other cases such an id is not received. It means that you will not be able to place orders or execute other methods. You will be gettin Not connected error. In spite of such error has not been received on the first step. Such behaviour has been confirmed on both - Windows and Linux. 



Correct output