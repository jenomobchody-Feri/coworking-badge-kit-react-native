# React Native TypeScript project: Coworking Badge Face Login with the FaceOnLive SDK

> Open coworking doors and desks with a face check instead of a badge.

**Engine:** React Native module, on device  
**Deployment:** Offline on device  
**Language:** TypeScript  
**SDK repo:** [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative)

## Run it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module as described in its README.
3. Run `npx react-native run-android` or `run-ios`.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## How it works

```
Camera  ->  App (TypeScript)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `App.tsx`
- `src/useVerification.ts`
- `package.json`

## About the use case

Members enrol once. Guests can get a temporary profile that expires with the booking.

## Notes

Keep your license key out of commits. If you improve the glue code, a pull request is welcome.
