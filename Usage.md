Basic Usage (RequestQueue)

1. Have your application class extend the TwistVolleyApplication
 ```
public class MyApplication extends TwistVolleyApplication {

        @Override
        public void onCreate() {
            //Your on code here
            super.onCreate();
        }
}
 ```

2. Get the RequestQueue using the TwistVolley Helper method
`RequestQueue requestQueue = TwistVolley.getRequestQueueFromApplication(this);`

3. Done! Now you can send any Volley request through the queue as before.

TwistImageLoader

1. Get a reference to the TwistImageLoader from the TwistVolleyApplication
`TwistImageLoader imageLoader = TwistVolley.getTwistImageLoaderFromApplication(this);`