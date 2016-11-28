1. First add a `SurfaceView` to your layout and give it an id

  ```xml
  <SurfaceView
    android:id="@+id/camera_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_above="@+id/info"
    />
  ```

1. Setup `SurfaceView` and `QREader` in `onCreate()`

  ```java
  // QREader
  private SurfaceView mySurfaceView;
  private QREader qrEader;
  ..

  @Override
  protected void onCreate(final Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    ..
    ..

    // Setup SurfaceView
    // -----------------
    mySurfaceView = (SurfaceView) findViewById(R.id.camera_view);

    // Init QREader
    // ------------
    qrEader = new QREader.Builder(this, mySurfaceView, new QRDataListener() {
      @Override
      public void onDetected(final String data) {
        Log.d("QREader", "Value : " + data);
        text.post(new Runnable() {
          @Override
          public void run() {
            text.setText(data);
          }
        });
      }
    }).facing(QREader.BACK_CAM)
        .enableAutofocus(true)
        .height(mySurfaceView.getHeight())
        .width(mySurfaceView.getWidth())
        .build();

  }
  ```

  *where* 
    + `Builder` takes in arguments as `Builder(context, surfaceview, qrdatalistner)`
    + **[Optional]** To modify further you can call  below functions on the `Builder` before calling the `build()`
      + `enableAutofocus(boolean autofocus_enabled)`  // Default is `true`
      + `width(int width)` // Default is `800`
      + `height(int height)` // Default is `800`
      + `facing(int facing)` // Default is `QREader.BACK_CAM`
        + where argument can be one of  `QREader.BACK_CAM` , `QREader.FRONT_CAM`


1. Initialize and Start in `onResume()`

  ```java
    @Override
    protected void onResume() {
      super.onResume();

      // Init and Start with SurfaceView
      // -------------------------------
      qrEader.initAndStart(mySurfaceView);
    }
  ```
1. Cleanup in `onPause()`

  ```java
    @Override
    protected void onPause() {
      super.onPause();

      // Cleanup in onPause()
      // --------------------
      qrEader.releaseAndCleanup();
    }
  ```
1. Some provided utility functions which you can use
  + To check if the camera is running

    ```java
    boolean isCameraRunning = qrEader.isCameraRunning()
    ```

  + To stop `QREader`

      ```java
      qrEader.stop();
      ```
  + To start `QREader`

      ```java
      qrEader.start();
      ```

> NOTE : 

> 1. Check the included sample app for a working example.
> 2. The library uses `android.permission.CAMERA` permission implicitly. For Android 
platforms Marshmallow and above you need to make sure the permission is requested during  
runtime and granted for QREader to function.
> 3. The `onDetected(final String data)` function call returns the data string on a different
 thread, so in order for you to show the result on the main thread you need to use a handler. 

P.S : You can use this nice [QR Code generator](https://www.the-qrcode-generator.com/) to test.