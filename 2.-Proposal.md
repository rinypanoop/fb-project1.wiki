
# **Purpose:**

We intend to build a web app "FB-AI COMPANION", wherein Facebook users have an option of running AI on their photos, retrieved from their fb account. The Google Vision API is used to run Computer Vision Analysis on those user-photos. The labels which have 98% or above match from the google analysis will be  stored in the Google Datastore, along with the URL of the respective photos.  These labels will be dynamically provided as a navigable link on the left panel of the app. Users of this app can navigate to these labels and view respective photos. User also has an option to provide a date range to be able to view photos from within that range. User also has an option of sharing any selected photo to Twitter.

# Highlights: 
Different users will have different navigable links based on the type of photos they have. The app is not maintaining any hard-coded navigable link. 


# UI Mock-up 




![](https://github.com/rinypanoop/fb-project1/blob/main/screenshots/1.png)


***



![](https://github.com/rinypanoop/fb-project1/blob/main/screenshots/4.png)


***


![](https://github.com/rinypanoop/fb-project1/blob/main/screenshots/5.png)



# Sample data store:

![](https://github.com/rinypanoop/fb-project1/blob/main/screenshots/6.png)


Data Store:

```
{
	"user_id": "10233",
	"image_url": "https://cloud.google.com/imagesfb/10233/flower.jpeg",
	"labels": ["Flower", "Flowering Plant", "Petal", "Plant"],
	 "fb_post_date": "02/04/2020"
}
```

![](https://github.com/rinypanoop/fb-project1/blob/main/screenshots/7.png)




# Requirements:
1. User should be able to login using their facebook ID.
2. User should be viewing the home page of the app with a default date range. This date range will provide a time period over which the app will fetch user-photos from FB.
3. For the first time when user login, there will not be any images or labels to display.
4. When there are no images, a  ‘Please wait while loading’ can be displayed.
5. The app will fetch the images from FB stored in Google data store and run the Google Vision analytics. These results from the analytics will provide us labels which will be stored in the database along with the user's facebook ID and the URL of the respective photo. This will help us to avoid storing same image again in the db.
6. The labels which are more than 98%, will help to build the navigable links on the left panel dynamically.
7. Once the analytics is completed, the app will prepare the left menu (label) options dynamically which is now ready to be displayed on the app page for the user to view and select.
8. Users can now select a label from the left menu which will load the corresponding images on the right panel, along with an option to share a tweet on the Twitter.


