# OpenCode iOS 18: SideStore source

This repo is the public SideStore source for the opencode-ios18 builds. The app itself is developed in a private repo; this one only hosts the source file and the release IPAs so SideStore can fetch them without any GitHub login.

## Add it in SideStore

1. Open SideStore and go to Sources.
2. Add this URL:

   https://raw.githubusercontent.com/LittleStrawberry14/opencode-ios18-source/main/apps.json

3. Refresh the source, open the OpenCode app page, and install. SideStore signs it with your own Apple ID as usual.

## Updates

When a new version is published here (a new GitHub Release plus an updated apps.json), it shows up in SideStore on the next source refresh and updates in place over the installed build. Version and build numbers go up with every release, so upgrades install cleanly.

## About the app

OpenCode for iOS 17 and 18: a native Swift port of the official OpenCode V2 client, built from the public Android app as the spec because the official iOS app requires iOS 26. It pairs with your own OpenCode V2 server and needs iOS 17.0 or later.
