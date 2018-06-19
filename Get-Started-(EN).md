## 1. Unity Plugin Setup

#### 1.1 Creating a Unity Project

1.1.1 Create a new Unity Project.
![](https://github.com/imobile-maio/maio-Unity-Plugin/blob/wiki/001.png)

1.1.2 Enter the required fields. This example uses the following values:

| Item | Value |
| :-: | :-: |
| Project name | MaioUnitySample |
| 3D / 2D | 2D |

1.1.3 Click [Create] and create the project.

#### 1.2 Adding Maio Plugin to the project

1.2.1 Open maio.unitypackage while the project is open.

![](https://github.com/imobile-maio/maio-Unity-Plugin/blob/wiki/002.png)

1.2.2 Make sure everything is checked and click [Import].

1.2.3 Check to make sure that Maio.framework is in Plugins/iOS and maio.aar is in Plugins/Android.

![](https://github.com/imobile-maio/maio-Unity-Plugin/blob/wiki/003.png)

Get the latest SDK versions from below and replace the ones in the project.
* [maio-iOS-SDK/Releases](https://github.com/imobile-maio/maio-iOS-SDK/releases)
* [maio-Android-SDK](https://github.com/imobile-maio/maio-Android-SDK/releases)

## 2. Displaying Ads

#### 2.1 Code Example

* Initialize the SDK and register for Ad Finished event.

```csharp
// Sample01.cs

using UnityEngine;
using System.Collections;

public class Sample01 : MonoBehaviour
{
    #if UNITY_IOS
    public const string MaioMediaId = "DemoPublisherMedia";
    #elif UNITY_ANDROID
    public const string MaioMediaId = "DemoPublisherMediaForAndroid";
    #else
    public const string MaioMediaId = "DemoPublisherMedia";
    #endif

    // Use this for initialization
    void Start ()
    {
    // Register to receive events from the SDK.	
	Maio.OnFinishedAd += OnFinishedAd;

	// Set SDK to test mode. Comment out when it is time to release your app.
	Maio.SetAdTestMode (true);
	// Initialize the SDK 
	// Change MaioMediaId with your MediaId from the publisher dashboard.
	Maio.Start (MaioMediaId);

        // ... omitted ...

    }

    // ... omitted ...

}
```

* Display Ad button and reward code.

```csharp
    // ... omitted ...

    // Method is run when button is tapped.
    public void OnShowAd()
    {
        if (Maio.CanShow())
        {
	    Maio.Show();
	}
    }

    // Event called when Ad has finished.
    // Use this method to reward the user for watching the Ad.    
    public void OnFinishedAd(string zoneId,
        int playtime,
        bool skipped,
        string rewardParam)
    {
    }

    // ... omitted ...
```

* Release event when scene transitions.

```csharp
    // ... omitted ...

    // Called when gameobject is destroyed.
    public void OnDestroy()
    {
        // Event is release when gameobject is destroyed.
	Maio.OnFinishedAd -= HandleOnFinishedAd;
    }

    // ... omitted ...
```

## 3. Event types

By setting listeners you can capture events from Maio SDK.
For more information on how to set them up reference 「2.1 Code Example」.

* OnInitialized

```csharp
/// <summary>
/// Called when SDK has inititialized
/// </summary>
public void OnInitialized()
{
    
}
```

* OnChangedCanShow

```csharp
/// <summary>
/// Called when SDK status change from Can Show video to Cannot Show Video event
/// </summary>
/// <param name="zoneId">Status changed zoneId</param>
/// <param name="newValue">Current Status. `true` = Can Show Video `false` = Cannot Show Video</param>
public void OnChangedCanShow(string zoneId, bool newValue)
{
    
}
```

* OnStartAd

```csharp
/// <summary>
/// Called when video starts.
/// Only called once, not called on replays.
/// </summary>
/// <param name="zoneId">ZoneId for ad being played</param>
public void OnStartAd(string zoneId)
{
    
}
```

* OnFinishedAd

```csharp
/// <summary>
/// Called when video finished playing.
/// Only called once, not called on replays.
/// </summary>
/// <param name="zoneId">ZoneId for ad being played</param>
/// <param name="playtime">Amount of seconds video was actually played</param>
/// <param name="skipped">If video was skipped `true` else `false`</param>
/// <param name="rewardParam">Reward parameter</param>
public void OnFinishedAd(string zoneId, 
    int playtime,
    bool skipped,
    string rewardParam)
{
    
}
```

* OnClickedAd

```csharp
/// <summary>
/// Called when end card is clicked going to store/website.
/// </summary>
/// <param name="zoneId">ZoneId for ad being clicked</param>
public void OnClickedAd(string zoneId)
{
    
}
```

* OnClosedAd

```csharp
/// <summary>
/// Called when the ad is closed.
/// </summary>
/// <param name="zoneId">ZoneId for closed ad</param>
public void OnClosedAd(string zoneId)
{
    
}
```

* OnFailed

```csharp
/// <summary>
/// Called when there is an SDK error.
/// </summary>
/// <param name="zoneId">ZoneId that caused error</param>
/// <param name="reason">Reason for error</param>
public void OnFailed(string zoneId, Maio.FailReason reason)
{
    
}
```

## Note

### Other Linker Flags (maio iOS SDK version >= v1.3.0)

"maio iOS SDK" In versions 1.3.0 and later, `zlib` is required.

Add `-lz` to "Other Linker Flags".
1. Build Xcode project by Unity.
2. Open Xcode project.
3. Add `-lz` to [ProjectSettings] >　[TARGETS:Unity-iPhone] > [Build Settings] > [Other Linker Flags]

![](https://github.com/imobile-maio/maio-Unity-Plugin/blob/wiki/004.png)