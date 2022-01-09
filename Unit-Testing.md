# JUnit

* Add following dependency to build.gradle

        testImplementation 'junit:junit:4.+'
        testImplementation 'com.google.truth:truth:1.0.1'
    
* Create a Test Model where the function will be which need to be tested
           
            package edu.cseju.techshopju.model;
            
            import android.content.Intent;
            import android.net.Uri;
            
            public class TestModel {
                public TestModel() {
                }
            
                public boolean checkName(String name)
                {
                    if (name.isEmpty())
                        return false;
                    return true;
                }
            
                public boolean checkPrice(String price)
                {
                    if (price.isEmpty() || Integer.parseInt(price) == 0)
                    {
                        return false;
                    }
                    return true;
                }
            
                public boolean checkFileUri(Uri uri)
                {
                    if (uri == null)
                        return false;
                    return true;
                }
            
            }
