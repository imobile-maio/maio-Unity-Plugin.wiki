## Maio Class

### Properties
- [SdkVersion](#sdkversion)

### Methods
- [SetAdTestMode(bool adTestMode)](#setadtestmodebool-adtestmode)
- [Start(string mediaId)](#startstring-mediaid)
- [CanShow()](#canshow)
- [CanShow(string zoneId)](#canshowstring-zoneid)
- [Show()](#show)
- [Show(string zoneId)](#showstring-zoneid)

### Events
- [OnInitialized](#oninitialized)
- [OnChangedCanShow](#onchangedcanshow)
- [OnStartAd](#onstartad)
- [OnFinishedAd](#onfinishedad)
- [OnClickedAd](#onclickedad)
- [OnClosedAd](#onclosedad)
- [OnFailed](#onfailed)

### Delegates
- [InitializedEventHandler()](#initializedeventhandler)
- [ChangedCanShowEventHandler(string zoneId, bool newValue)](#changedcanshoweventhandler)
- [StartAdEventHandler(string zoneId)](#startadeventhandler)
- [FinishedAdEventHandler(string zoneId, int playtime, bool skipped, string rewardParam)](#finishedadeventhandler)
- [ClickedAdEventHandler(string zoneId)](#clickedadeventhandler)
- [ClosedAdEventHandler(string zoneId)](#closedadeventhandler)
- [FailedEventHandler(string zoneId, FailReason reason)](#failedeventhandler)

### [FailReason Enum](#failreason-enum-1)

## Maio Class

### Properties
--
#### SdkVersion
Get maio SDK version number.
##### Version
v1.0.1 +

##### Declaration

```csharp
public static string SdkVersion { get; }
```


### Methods
--
#### SetAdTestMode(bool adTestMode)
Set SDK to test mode.
##### Parameters
- *adTestMode*

  To run the SDK in test mode use true, otherwise use false.
  Set test mode to `true` while developing your app and `false` once released to Store （default value is `false`）.

##### Declaration

```csharp
public static void SetAdTestMode(bool adTestMode);
```
--
#### Start(string mediaId)
Initialize the SDK.
##### Parameters
- *mediaId*

  Get from Maio Publisher Dashboard

##### Declaration

```csharp
public static void Start(string mediaId);
```
--
#### CanShow()
Default zone is ready to show a video ad `true` is returned, else `false` is returned.
##### Declaration

```csharp
public static bool CanShow();
```
--
#### CanShow(string zoneId)
Specified zone is ready to show a video ad `true` is returned, else `false` is returned.
##### Parameters
- *zoneId*

  ZoneId of the zone you want to display a video ad for.

##### Declaration

```csharp
public static bool CanShow(string zoneId);
```
--
#### Show()
Display video ad for default zone.

##### Declaration

```csharp
public static void show();
```
--
#### Show(string zoneId)
Display video ad for specified zone.
##### Parameters
- *zoneId*

  ZoneId of the zone you want to display a video ad for.

##### Declaration

```csharp
public static void Show(string zoneId);
```

### Events
--
#### OnInitialized
Called when all zones have been prepared.

##### Declaration

```csharp
public static event InitializedEventHandler OnInitialized;
```

##### See also
[InitializedEventHandler](#initializedeventhandler)

--
#### OnChangedCanShow
Called when a zones status has changed from Can Show Video to Cannot Show Video.

##### Declaration

```csharp
public static event ChangedCanShowEventHandler OnChangedCanShow;
```

##### See also
[ChangedCanShowEventHandler](#changedcanshoweventhandler)

--
#### OnStartAd
Called when video starts.  
Only called once, not called on replays.

##### Declaration

```csharp
public static event StartAdEventHandler OnStartAd;
```

##### See also
[StartAdEventHandler](#startadeventhandler)

--
#### OnFinishedAd
Called when video finished playing.  
Only called once, not called on replays.

##### Declaration

```csharp
public static event FinishedAdEventHandler OnFinishedAd;
```

##### See also
[FinishedAdEventHandler](#finishedadeventhandler)

--
#### OnClickedAd
Called when end card is clicked going to store/website.

##### Declaration

```csharp
public static event ClickedAdEventHandler OnClickedAd;
```

##### See also
[ClickedAdEventHandler](#clickedadeventhandler)

--
#### OnClosedAd
Called when the ad is closed.

##### Declaration

```csharp
public static event ClosedAdEventHandler OnClosedAd;
```

##### See also
[ClosedAdEventHandler](#closedadeventhandler)

--
#### OnFailed
Called when there is an SDK error.
SDK error are for debugging purpose only.

##### Declaration

```csharp
public static event FailedEventHandler OnFailed;
```

##### See also
[FailedEventHandler](#failedeventhandler)

### Delegates
--
#### InitializedEventHandler
[OnInitialized](#oninitialized) event handler.

##### Declaration

```csharp
public delegate void InitializedEventHandler();
```
--
#### ChangedCanShowEventHandler
[OnChangedCanShow](#onchangedcanshow) event handler.

##### Declaration

```csharp
public delegate void ChangedCanShowEventHandler(string zoneId, bool newValue);
```
--
#### StartAdEventHandler
[OnStartAd](#onstartad) event handler.

##### Declaration

```csharp
public delegate void StartAdEventHandler(string zoneId);
```
--
#### FinishedAdEventHandler
[OnFinishedAd](#onfinishedad) event handler.

##### Declaration

```csharp
public delegate void FinishedAdEventHandler
(string zoneId, int playtime, bool skipped, string rewardParam);
```
--
#### ClickedAdEventHandler
[OnClickedAd](#onclickedad) event handler.

##### Declaration

```csharp
public delegate void ClickedAdEventHandler(string zoneId);
```
--
#### ClosedAdEventHandler
[OnClosedAd](#onclosedad) event handler.

##### Declaration

```csharp
public delegate void ClosedAdEventHandler(string zoneId);
```
--
#### FailedEventHandler
[OnFailed](#onfailed) event handler.

##### Declaration

```csharp
public delegate void FailedEventHandler(string zoneId, FailReason reason);
```
--
### FailReason Enum
maio SDK Error types

* *AdStockOut*

  Out of ads
* *NetworkConnection*

  Network connection error
* *NetworkClient*

  HTTP status 4xx client error
* *NetworkServer*

  HTTP status 5xx server error
* *Sdk*

  SDK Error
* *DownloadCancelled*

  Creative download cancelled
* *VideoPlayback*

  Video playback error
* *Unknown*

  Unknown error
