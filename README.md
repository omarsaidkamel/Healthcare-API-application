# Healthcare App — Flutter API/UI Prototype

A Flutter healthcare interface exploring login, a patient profile, result categories, a queuing screen and doctor information. It combines local sample models with experimental HTTP/Odoo integrations.

## Explore the flow

- Login screen and navigation to the main area.
- Patient profile with prescription, laboratory and X-ray result categories.
- Queuing/reservation information.
- Doctor cards and profile details.

This is a learning prototype; it is not a verified medical-record or appointment service.

## Configure before running

[pubspec.yaml](pubspec.yaml) requires Dart `>=2.7.0 <3.0.0` and older `http`/`odoo_api` packages. Use a compatible legacy Flutter SDK, or migrate the code and dependencies in a separate development task before using Dart 3.

The UI code contains fixed external/local-host API URLs. Replace the integration URLs and any test authentication values in [loginUi.dart](lib/UI/loginUi.dart), [doctorsUi.dart](lib/UI/doctorsUi.dart) and [queuingUi.dart](lib/UI/queuingUi.dart) with your own local/mock backend before testing. No backend server is provisioned by this repository. Use fictional data and test accounts.

With a compatible SDK and a configured Android test device:

```bash
flutter pub get
flutter devices
flutter run -t lib/Main.dart
```

The capital **M** in `lib/Main.dart` matters on case-sensitive systems. API-dependent screens require a reachable backend returning the shapes expected by the model classes; a fresh checkout does not guarantee working login or live data.

## Example walkthrough

After configuring a mock/local service, open the login screen, navigate to the main area using your test flow, then switch between **Profile**, **Queuing System** and **Doctors**. Inspect the model classes when adapting the response JSON rather than assuming compatibility with an arbitrary healthcare API.

## Source map

- [Main.dart](lib/Main.dart): application entry point.
- [MainHC.dart](lib/MainHC.dart): main tab/page navigation.
- [UI](lib/UI): screens and experimental integrations.
- [Models](lib/Models): data models.

## Existing previews

Selected historical UI previews from the original README are retained below. Profile captures containing personal and health-related fields are omitted from this gallery. These images are not evidence of a freshly tested build or functioning live service.

![Historical login screen](https://user-images.githubusercontent.com/75030145/126877491-a4e49efa-c7e7-4b9c-88c2-0bc5750e5c72.png)
![Historical queuing interface](https://user-images.githubusercontent.com/75030145/126877603-02b90412-6367-4373-8962-0e046a1a5a49.png)
![Historical doctor directory](https://user-images.githubusercontent.com/75030145/126877608-879b9c0c-0fba-494a-9577-f8698a7490f6.png)
