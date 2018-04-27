**Face Detection:**

Initially we set up Mobile Vision dependency in build.gradle to make use to camera for face detection.
The <meta-data> tag is used while detecting the face API with <uses-feature> and <uses-permission> tag for camera and accessing external storage has to be added.
<uses-feature
    android:name="android.hardware.camera"
    android:required="true"/>
<uses-permission
    android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>

Coming to the User Interface part, LinearLayout has been used to simply display the eye, nose and smile movements. These movements are calculated based on the angle and dimensions of the captured face such as the ends of the mouth, eyes focused.
Once the detect face is clicked, the camera captures the image content in the form of a bitmap image after the user has granted permission.
if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
    takePicture();

Bitmap bitmap = decodeBitmapUri(this, imageUri);
if (detector.isOperational() && bitmap != null) {
    editedBitmap = Bitmap.createBitmap(bitmap.getWidth(), bitmap
            .getHeight(), bitmap.getConfig());
    float scale = getResources().getDisplayMetrics().density;
    Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);
    paint.setColor(Color.rgb(255, 61, 61));
    paint.setTextSize((int) (14 * scale));
    paint.setShadowLayer(1f, 0f, 1f, Color.WHITE);
    paint.setStyle(Paint.Style.STROKE);
    paint.setStrokeWidth(3f);
    Canvas canvas = new Canvas(editedBitmap);
    canvas.drawBitmap(bitmap, 0, 0, paint);

The image is captured and stored on the external storage of the device.
imageUri = FileProvider.getUriForFile(MainActivity.this,
                BuildConfig.APPLICATION_ID + ".provider", photo);
        intent.putExtra(MediaStore.EXTRA_OUTPUT, imageUri);

The failed image load is also being handled when the image capture is not done properly.
Using Frame, Face and Landmark:
Once the image is captured, we are using Frames to calculate the image contents using import com.google.android.gms.vision.Frame;

import com.google.android.gms.vision.face.Face uses the rectangle to capture the face contents.

canvas.drawRect(
        face.getPosition().x,
        face.getPosition().y,
        face.getPosition().x + face.getWidth(),
        face.getPosition().y + face.getHeight(), paint);

Further, the probability of the eyes and smile is calculated using the getWidth() and getHeight() properties.

Finally, using the Landmark feature, we are encircling the eyes and smile points to get the positions.
import com.google.android.gms.vision.face.Landmark;

 	for (Landmark landmark : face.getLandmarks()) {
                    int cx = (int) (landmark.getPosition().x);
                    int cy = (int) (landmark.getPosition().y);
                    canvas.drawCircle(cx, cy, 5, paint);


**Screenshots:**
Output screenshot with minimal smile output 

![](https://github.com/Tvamshi13/CS5590MobileWebProgramming/blob/master/Mobile%20Assignment%202/Documentation/Screenshot_35.png)

![](https://github.com/Tvamshi13/CS5590MobileWebProgramming/blob/master/Mobile%20Assignment%202/Documentation/Screenshot_36.png)
**Conclusion:**
Finally, we have the android app which has Face Detection capabilities, which uses the help of setLandmarkType(ALL_LANDMARKS) and setClassificationType(ALL_CLASSIFICATIONS) features. This would identify all the facial landmarks and classifications on a detected face.

Further, this app can be used to extend facial recognition features using Android Mobile Vision Suite apps.

