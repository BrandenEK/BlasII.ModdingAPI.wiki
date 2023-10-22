# Blasphemous 2 Modding API Documentation

## BlasIIMod

Every mod should derive from this class in order to be registered by the mod loader and receive the benefits of the API

## Events

```cs
void OnInitialize()
```
Called once when the application starts, at the same time as the in-game managers

```cs
void OnDispose()
```
Called once when the application closes, at the same time as the in-game managers

```cs
void OnUpdate()
```
Called once every frame

```cs
void OnSceneLoaded(string sceneName)
```
Called when a new level or the main menu is loaded

```cs
void OnSceneUnloaded(string sceneName)
```
Called when a new level or the main menu is unloaded

```cs
void OnNewGameStarted()
```
Called when a new game is started on the slots menu

## Logging

Every mod has 4 different methods of logging information to the console

```cs
public void Log(object message)
```
Logs a message in grey

```cs
public void LogWarning(object warning)
```
Logs a message in yellow

```cs
public void LogError(object error)
```
Logs a message in red

```cs
public void LogCustom(object message, Color color)
```
Logs a message in a custom color

## Modules

Every BlasIIMod has its own modules that provide functionality related to a specific purpose
- [AudioHandler](https://github.com/BrandenEK/BlasII.ModdingAPI/wiki/audio)
- [InputHandler](https://github.com/BrandenEK/BlasII.ModdingAPI/wiki/input)
- [FileHandler](https://github.com/BrandenEK/BlasII.ModdingAPI/wiki/files)
- [LocalizationHandler](https://github.com/BrandenEK/BlasII.ModdingAPI/wiki/localization)