# ZipVPN

Android Studio starter project with GitHub Actions cloud build.

## Build APK
Open the Actions tab, choose **Build ZipVPN APK**, run the workflow, then download the **ZipVPN-debug-apk** artifact from the completed run.

## Current status
This is an early UI/build scaffold, not a functioning VPN client. It does not route traffic. A real WireGuard userspace engine and supported Cloudflare WARP integration still need to be added and tested. Split tunneling must be applied to the actual VPN builder before establishing the tunnel.
