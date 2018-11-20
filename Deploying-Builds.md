Deployment is controlled by tags on the repository. Currently, there are two types of builds: alpha and beta.

## Alpha Builds
Alpha builds are intended for internal use by the wallet-team. This includes cutting edge features under development, used more for discussion than stability. To distribute a build, it must first be triggered and then released.

**Triggers.** To trigger an alpha build, simply tag the repository with a tag in the format v*.*.*-alpha. For example `v1.0.5-alpha`. This will cause BitRise to pull the tag, compile the code, package the build and upload that APK to DeployGate.

**Releases.** To release a build that has been triggered, visit the deploygate page and select "Update Distribution" from the menu. Then in the "Update Version" section, select the latest version that was uploaded. This will cause all testers to get a notification that a new build is available for download. Users will have to take action to manually install the build from that notification.

**Artifacts.** Once a build is triggered, a Slack message will be sent to the internal wallet team member channel as well as the general channel for wallet builds. It will include a link to the DeployGate install page where the latest APK has been uploaded.

## Beta Builds


### Links
* [DeployGate Alpha Releases](https://deploygate.com/distributions/9fcc46c248b1ff2426c304d3980506656d317f71)
* [DeployGate Beta Releases](https://deploygate.com/distributions/d9f854ce4714e88a26ce6096c5f60ed2447f84dc)
* [Bitrise Project](https://app.bitrise.io/app/3f9040b242d98534#)