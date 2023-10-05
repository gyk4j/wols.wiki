# Starting WOLS

Run

```
java -jar /opt/wols-x.x.x/wols-x.x.x-SNAPSHOT.jar
```

Create a Desktop launcher if you want *(Optional)*

# First Run and Granting User Consents/Agreements

[[assets/images/ubuntu/01.welcome.png|alt=Ubuntu Welcome]]
[[assets/images/fedora/01.welcome.png|alt=Fedora Welcome]]

* Click **Let's Go**

[[assets/images/ubuntu/02.license.png|alt=Ubuntu Terms and Conditions]]
[[assets/images/fedora/02.license.png|alt=Fedora Terms and Conditions]]

* Click **Accept & Continue**

[[assets/images/ubuntu/03.privacy.png|alt=Ubuntu Privacy Policy]]
[[assets/images/fedora/03.privacy.png|alt=Fedora Privacy Policy]]

* Click **Accept & Continue**

# Running Setup

The primary purpose of WOLS is to setup a working connection profile for 
Wireless@SG.

To run setup, click **Setup** in the side bar.

* Click **Singtel** or **Starhub** as selected operator
* Type **Date of Birth**
* Type **Your Mobile Number**
* Type **Confirm Mobile Number**
* Check **I agree to the terms and conditions**
* Click **Next**

[[assets/images/ubuntu/04.setup.1.png|alt=Ubuntu Registration]]
[[assets/images/fedora/04.setup.1.png|alt=Fedora Registration]]

> **NOTE**<br>
> It is not possible to use a foreign mobile phone number as I do not have one
> for adequate testing. 
>
> `wasg-register.py` has the same limitation. 
>
> In the official IMDA app, it is possible to register for 
> Wireless@SG using a international/foreign mobile phone number.
>
> Thus, for now, WOLS accepts exclusively for Singaporean local mobile number 
> only and the country dropdown list option defaults to *(+65) Singapore* which 
> cannot be changed by the user.

* Check 6-digit PIN received in mobile phone SMS 
* Type PIN in textbox before countdown timer runs out
* Click **Next**

[[assets/images/ubuntu/05.setup.2.png|alt=Ubuntu Verification]]
[[assets/images/fedora/05.setup.2.png|alt=Fedora Verification]]
[[assets/images/ubuntu/06.setup.3.png|alt=Ubuntu Verification]]
[[assets/images/fedora/06.setup.3.png|alt=Fedora Verification]]

* Click **Proceed**

[[assets/images/ubuntu/07.setup.4.png|alt=Ubuntu Configuration]]
[[assets/images/fedora/07.setup.4.png|alt=Fedora Configuration]]

# Locating Hotspots

You can locate nearby Wireless@SG hotspots using the map.

Each yellow circle with a Wi-Fi symbol represents a Wi-Fi hotspot.

> **NOTE**<br>
> The list of hotspots is never updated in WOLS as it is currently a manual
> process.

To browse and locate any hotspots,

* Click **Hotspots** in the side bar

[[assets/images/ubuntu/08.hotspots.1.png|alt=Ubuntu Hotspots]]
[[assets/images/fedora/08.hotspots.1.png|alt=Fedora Hotspots]]

* Drag mouse to pan as required
* Scroll mouse wheel to zoom in and out

[[assets/images/ubuntu/08.hotspots.2.png|alt=Ubuntu Hotspots Zoomed-in]]
[[assets/images/fedora/08.hotspots.2.png|alt=Fedora Hotspots Zoomed-in]]

# Running Speed Test and System/Network Diagnostics

WOLS allows users to run a speed test and diagnostic test easily.

* Click **Speed Test** in the side bar.

[[assets/images/ubuntu/09.speedtest.png|alt=Ubuntu Speed Test]]
[[assets/images/fedora/09.speedtest.png|alt=Fedora Speed Test]]

## Running Speed Test

To run a speed test,

* Click **Launch** under *Speed Test*
* The default web browser (e.g. Mozilla Firefox) would open.

## Running Network Diagnostics

A diagnostic test probes the system and network information to help provide
information for troubleshooting purposes.

To run a diagnostic test,

* Click **Run Network Diagnostics**

[[assets/images/ubuntu/10.diagtest.1.png|alt=Ubuntu Diagnostics Test]]
[[assets/images/fedora/10.diagtest.1.png|alt=Fedora Diagnostics Test]]

* Please wait while information is collected.

[[assets/images/ubuntu/11.diagtest.2.png|alt=Ubuntu Diagnostics Test]]
[[assets/images/fedora/11.diagtest.2.png|alt=Fedora Diagnostics Test]]


# Checking News Updates

To read the news,

* Click **News** in the side bar.

[[assets/images/ubuntu/12.news.1.png|alt=Ubuntu News]]
[[assets/images/fedora/12.news.1.png|alt=Fedora News]]

* Click any news title or **Read more >**.

[[assets/images/ubuntu/13.news.2.png|alt=Ubuntu News]]
[[assets/images/fedora/13.news.2.png|alt=Fedora News]]

* Click **< Back** when done reading.

# Updating Content

Content refers to the hotspot list, news, FAQs and contact information that can
be downloaded and cached locally on device for offline use. Content can only be
updated when there is a working Internet connection.

> **NOTE**<br>
> Content is never/seldom updated in WOLS as it is currently a manual process;
> there is no automated data refreshing from the latest official IMDA source.

* Click **Update Content** in the side bar.

To update the content once manually,

* Click **Update Now!** 

When Auto-update is active, WOLS will check and download a new version (if
available) from a remote update server source containing the latest information
on Wireless@SG each time it is run. However, do note that WOLS is seldom run on
a daily or regular basis once the connection profile is configured correctly.

To enable or disable auto-update,

* Click **Auto-update on launch** switch to toggle its status

[[assets/images/ubuntu/14.update.png|alt=Ubuntu Update Content]]
[[assets/images/fedora/14.update.png|alt=Fedora Update Content]]


# Reading FAQs

To read the FAQs,

* Click **FAQs** in the side bar.

[[assets/images/ubuntu/15.faq.1.png|alt=Ubuntu FAQs]]
[[assets/images/fedora/15.faq.1.png|alt=Fedora FAQs]]

* Click any FAQ.

[[assets/images/ubuntu/16.faq.2.png|alt=Ubuntu FAQ]]
[[assets/images/fedora/16.faq.2.png|alt=Fedora FAQ]]

* Click **< Back** when done reading.

# Finding Contact Information

Should you have any queries or to report a problem with Wireless@SG, you can 
contact one of the Wireless@SG operators. 

To find the contact information for the participating Wireless@SG operators,

* Click **Contact Us** in the side bar.

[[assets/images/ubuntu/17.contact.png|alt=Ubuntu Contact Us]]
[[assets/images/fedora/17.contact.png|alt=Fedora Contact Us]]

> **NOTE**<br>
> During testing, it seems like the links would open or fail to open in the 
> default web browser by the Java Runtime Environment (JRE) for different Linux 
> distributions. The behavior is inconsistent across distributions and there is 
> nothing the application developer can do.
> <br>
> *TLDR: If it works, it's a bonus. If it doesn't, just move on.*

# Viewing Terms and Conditions

WOLS is currently licensed under the [Eclipse Public License 2.0](https://www.eclipse.org/legal/epl-2.0/).

To view the license,

* Click **Terms and Conditions** in the side bar.

[[assets/images/ubuntu/18.license.png|alt=Ubuntu Terms and Conditions]]
[[assets/images/fedora/18.license.png|alt=Fedora Terms and Conditions]]

# Viewing Privacy Policy

To view the privacy policy,

* Click **Privacy Policy** in the side bar.

[[assets/images/ubuntu/19.privacy.png|alt=Ubuntu Privacy Policy]]
[[assets/images/fedora/19.privacy.png|alt=Fedora Privacy Policy]]