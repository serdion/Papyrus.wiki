ClixitGallery is an Ruby on Rails -powered image gallery with user authentication and image-tagging functionality. The purpose of ClixitGallery is to provide an easy way to keep a collection of images that can be filtered by their tags for later viewing.

[dev diary](https://github.com/serdion/ClixitGallery/wiki/Development-diary)

##Use cases
The software has the following main use-cases:
- Uploading an image
- Creating a tag
- Tagging an image
- Registering an account
- Signing in

##Models
<img src="https://github.com/serdion/ClixitGallery/raw/master/docs/yuml.png"/>

##How to
1. Sign up
2. Sign in
3. Upload image
4. Click the image in the index view to show it
5. Add new tags in the tags view
6. Add tags to images in an images view
7. Filter images by tag in the image index view

##Testing
RSpec testing mostly validates valid input for the various models. Signing in tested automatically, but various other features, like uploading images and tags tested by hand.