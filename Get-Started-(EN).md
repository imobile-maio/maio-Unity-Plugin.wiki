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
	Maio.OnFinishedAd += HandleOnFinishedAd;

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
    public void HandleOnFinishedAd(string zoneId,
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

* OnInitialized ([example](https://github.com/imobile-maio/maio-Unity-Plugin/blob/7605d4aadd6873bf9b945a205f189501e3537e61/MaioPluginSample/Assets/MaioInitializer.cs#L73-L79))
* OnChangedCanShow ([example](https://github.com/imobile-maio/maio-Unity-Plugin/blob/7605d4aadd6873bf9b945a205f189501e3537e61/MaioPluginSample/Assets/MaioInitializer.cs#L81-L95))
* OnStartAd ([example](https://github.com/imobile-maio/maio-Unity-Plugin/blob/7605d4aadd6873bf9b945a205f189501e3537e61/MaioPluginSample/Assets/MaioInitializer.cs#L97-L104))
* OnFinishedAd ([example](https://github.com/imobile-maio/maio-Unity-Plugin/blob/7605d4aadd6873bf9b945a205f189501e3537e61/MaioPluginSample/Assets/MaioInitializer.cs#L106-L119))
* OnClickedAd ([example](https://github.com/imobile-maio/maio-Unity-Plugin/blob/7605d4aadd6873bf9b945a205f189501e3537e61/MaioPluginSample/Assets/MaioInitializer.cs#L121-L128))
* OnClosedAd ([example](https://github.com/imobile-maio/maio-Unity-Plugin/blob/7605d4aadd6873bf9b945a205f189501e3537e61/MaioPluginSample/Assets/MaioInitializer.cs#L130-L137))
* OnFailed ([example](https://github.com/imobile-maio/maio-Unity-Plugin/blob/7605d4aadd6873bf9b945a205f189501e3537e61/MaioPluginSample/Assets/MaioInitializer.cs#L139-L147))


## Note

### Other Linker Flags (maio iOS SDK version >= v1.3.0)

"maio iOS SDK" In versions 1.3.0 and later, `zlib` is required.

Add `-lz` to "Other Linker Flags".
1. Build Xcode project by Unity.
2. Open Xcode project.
3. Add `-lz` to [ProjectSettings] >　[TARGETS:Unity-iPhone] > [Build Settings] > [Other Linker Flags]

![](https://github.com/imobile-maio/maio-Unity-Plugin/blob/wiki/004.png)