### Basic Usage (RequestQueue)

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

### TwistImageLoader

1. Get a reference to the TwistImageLoader from the TwistVolleyApplication
`TwistImageLoader imageLoader = TwistVolley.getTwistImageLoaderFromApplication(this);`

2. Load an image using the get method
```
imageLoader.get("http://i.imgur.com/CKsV3ic.jpg",500,500,new TwistImageLoader.ImageLoadListener() {
            @Override
            public void onImageLoad(TwistImageContainer container, boolean success, boolean fromCache) {
                //Image is returned in the TwistImageContainer with the 
                // dimensions, url and id passed in the get method 
            }
        },0);
```