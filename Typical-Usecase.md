A typical use case would be , which works well with locking your device and when the app goes into background and then comes back in foreground
```java
   private SurfaceView surfaceView;
   private TextView textView_qrcode_info;
   QREader qrEader;
 
   @Override protected void onCreate(Bundle savedInstanceState) {
     ...
     ...
     
     surfaceView = (SurfaceView) findViewById(R.id.camera_view);
     textView_qrcode_info = (TextView) findViewById(R.id.code_info);
 
     qrEader = new QREader.Builder(this, surfaceView, new QRDataListener() {
       @Override public void onDetected(final String data) {
         Log.d("QREader", "Value : " + data);
         textView_qrcode_info.post(new Runnable() {
           @Override public void run() {
             textView_qrcode_info.setText(data);
           }
         });
       }
     }).build();
 
     qrEader.init();
   }
 
   @Override protected void onStart() {
     super.onStart();
     ...
 
     // Call in onStart
     qrEader.start();
   }
 
   @Override protected void onDestroy() {
     super.onDestroy();
     ..
 
     // Call in onDestroy
     qrEader.stop();
     qrEader.releaseAndCleanup();
   }
```