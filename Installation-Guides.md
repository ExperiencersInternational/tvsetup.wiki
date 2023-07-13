Get tvsetup working in an IPTV application of your choice!

## TVirl

**Not recommended for use since the Live Channels application is buggy and keeps showing no sources unless you mess around.**

### OS compatibility

Android TV (version unknown)

### Install required applications

2 applications are required for this, install them onto your device before proceeding.

* [Live Channels](https://play.google.com/store/apps/details?id=com.google.android.tv) or [Mochi Live TV ∆](https://play.google.com/store/apps/details?id=com.brunochanrio.mochitif.tv)
* [TVirl](https://play.google.com/store/apps/details?id=by.stari4ek.tvirl)

∆ Mochi Live TV is essentially a fork of Live Channels, so therefore you can use this instead of Live Channels. In this guide, Live Channels is used though. Please note that Live Channels is deprecated by Google though.

### The guide

Head over into your app library, and find the Live Channels option. Click on it to launch it.

![image](https://user-images.githubusercontent.com/56035537/235247863-8e2198a1-3c47-43e9-ab42-c4030bf611cc.png)

You'll be greeted with a set up screen, just click right a few times to get rid of it. You should then be at the sources screen, where we'll want to click on TVirl to set it up.

![image](https://user-images.githubusercontent.com/56035537/235248165-07ec4c37-7ecf-4859-a584-39398c7b73ee.png)

On the window that opens, select 'Playlist URL' and type the link below in.

```
https://experiencersinternational.github.io/tvsetup/config.m3u
```

![image](https://user-images.githubusercontent.com/56035537/235248618-333a4905-ddee-4c05-9d0c-9443576213d8.png)

Click 'Continue' and after that, click 'Install'.

![image](https://user-images.githubusercontent.com/56035537/235248872-ebfe8047-a9ca-4d1d-8c46-4510f2286aa6.png)

The channels will now be added. After that's done, click on 'TV!' to begin watching TV in Live Channels.

![image](https://user-images.githubusercontent.com/56035537/235249052-d6c96f2d-a00f-4285-9b54-a91c5d293dcd.png)

You've done everything that you need to get this set-up! Enjoy!

![image](https://user-images.githubusercontent.com/56035537/235249439-d79edb9e-78ac-4dd8-bd28-11bebd772ce7.png)

You may be able to record content with TVirl, but I'm not entirely sure whether it works.

## Jellyfin

You can also set this up on a Jellyfin server, which will allow you to record as much as you want with zero restrictions compared to other apps. Plus, all traffic is handled by the server (for example, if you connect to your server from abroad and watch TV, you won't run into any region blocking restrictions).

Jellyfin has a pretty good guide already available at https://jellyfin.org/docs/general/server/live-tv/setup-guide/. You'll need to follow the instructions for manual setup with M3U tuner, and input the following address for the File/URL field.

```
https://experiencersinternational.github.io/tvsetup/config.m3u
```

You'll then need to add guide data using XMLTV, with the following address.

```
https://raw.githubusercontent.com/dp247/Freeview-EPG/master/epg.xml
```