# xamarin-blog-samples
Code from Pierce's blog posts on the official Xamarin blog.

Category | Sample | Blog
--- | --- | ---
Azure | [Azure AD B2C](/azure/azure-ad-b2c) | [Authenticating Mobile Apps with Azure AD B2C](https://blog.xamarin.com/authenticating-mobile-apps-with-azure-active-directory-b2c/)
iOS | [AVFoundation Camera](/ios/avfoundation-camera) | [How to Display a Camera in Your iOS Apps](https://blog.xamarin.com/how-to-display-camera-ios-avfoundation/)
iOS | [Speech Recognition](/ios/ios-10-speech-recognition) | [Speech Recognition in iOS 10](https://blog.xamarin.com/speech-recognition-in-ios-10/)
Xamarin.Forms | [Platform Specifics](/xamarin-forms/platform-specifics) | [Bringing Platform-Specific Functionality to Xamarin.Forms Apps](https://blog.xamarin.com/bringing-platform-specific-functionality-to-xamarin-forms-apps/)
Xamarin.Forms | [Theming Apps](/xamarin-forms/theming-apps) | [Easy App Theming with Xamarin.Forms](https://blog.xamarin.com/easy-app-theming-with-xamarin-forms-styles/)

## MonkeyTweet samples

All three theming examples show a local sample post until credentials are
configured. The empty placeholders in `TweetViewModel.cs` prevent a request
on startup or refresh. Keep real consumer secrets out of source and mobile
builds. A production app should handle authentication on a trusted server.

## Before committing

Install [Gitleaks](https://github.com/gitleaks/gitleaks) (tested with 8.30.1)
and [pre-commit](https://pre-commit.com/), then run `pre-commit install` in
your checkout. The hook checks staged changes. To check the whole working
tree, run `gitleaks dir --redact .`. Local `.env` files are ignored by Git.
