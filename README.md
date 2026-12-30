# 와일드 헤이븐 디자인 시안

야생동물 보호구역을 복원하는 방치형 게임 **와일드 헤이븐**의 화면을 새로 잡으려고 Google AI Studio에서 뽑은 Jetpack Compose 시안입니다. 실제 앱이 아니라 색·글자·배치를 참고하는 용도입니다.

- 실제 앱 저장소: [wild-haven-idle-android](https://github.com/jeiel85/wild-haven-idle-android)
- 앱 소개 페이지: <https://jeiel85.github.io/wild-haven-idle-android/>

아래는 AI Studio가 만든 실행 안내입니다.

## Run Locally

**Prerequisites:**  [Android Studio](https://developer.android.com/studio)


1. Open Android Studio
2. Select **Open** and choose the directory containing this project
3. Allow Android Studio to fix any incompatibilities as it imports the project.
4. Create a file named `.env` in the project directory and set `GEMINI_API_KEY` in that file to your Gemini API key (see `.env.example` for an example)
5. Remove this line from the app's `build.gradle.kts` file: `signingConfig = signingConfigs.getByName("debugConfig")`
6. Run the app on an emulator or physical device
