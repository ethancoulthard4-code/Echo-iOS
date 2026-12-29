# Echo iPhone test build

Extract the archive. Put its contents at the root of a private GitHub repository, including .github/workflows/ios.yml. Push to main. Under Actions open Build Echo, download Echo-iPhone after success and extract the ZIP. Echo-unsigned.ipa needs signing before installation. Never put Apple credentials into this repository.

This test shell opens https://echochatuk.pages.dev over HTTPS and needs internet. It uses the existing service and requires a separate sign-in. Use a test account. Check sign-in, sending and receiving messages, attachments, microphone and camera on a real iPhone. Native push and background calling are not included. This build is for testing only.
