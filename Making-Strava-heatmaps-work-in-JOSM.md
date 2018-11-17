**2018-10-30**  :  This work-around has been made obsolete by the this JOSM plugin: [Strava Heatmap](https://github.com/JOSM/strava_heatmap)

***

Where available, the Strava [heatmaps](http://labs.strava.com/heatmap/) are very useful when aligning roads and imagery. 

### Issue
With the recent changes to the Global Heatmap, street-level detail is only available when logged into a Strava account. 
This, unfortunately, has made the default heatmap TMS less useful for improving Openstreetmap using JOSM: `tms[3,17]:​http://globalheat.strava.com/tiles/cycling/color1/{zoom}/{x}/{y}.png`

### Fix
To use the more detailed heatmap, sign-in (or sign-up for a free Strava account) and then retrieve the following values from your browser cookie key values
* CloudFront-Key-Pair-Id
* CloudFront-Policy
* CloudFront-Signature

![image](https://user-images.githubusercontent.com/5821688/40867761-836a9f34-6639-11e8-805d-292d6c93faef.png)
> To get these values: On Firefox, press Shift+F9. On Chrome, chrome://settings/cookies/detail?site=strava.com

and add the following TMS entry under Imagery Preferences in JOSM,  replacing *MYVALUE* with what you got from your browser

`tms[3,15]:https://heatmap-external-{switch:a,b,c}.strava.com/tiles-auth/both/bluered/{zoom}/{x}/{y}.png?Key-Pair-Id=MYVALUE&Policy=MYVALUE&Signature=MYVALUE`

