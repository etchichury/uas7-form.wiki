## Database tool

This is a simple application and it doesn't need a complex database nor a backend. So, I decided to use [Hive](https://pub.dev/packages/hive), a lightweight and key-value database for Dart. This way, all data is saved in the user's phone.

## Database models

What has to be stored:
- Day:
  - Date `DateTime`
  - Wheals score `int`
  - Itch score `int`
  - Total score `int`

- Week:
  - Week days `[Day]`
  - Week wheals score `int`
  - Week wheals score `int`
  - Week total score `int`