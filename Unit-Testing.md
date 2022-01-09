# JUnit

* Add following dependency to build.gradle

        testImplementation 'junit:junit:4.+'
        testImplementation 'com.google.truth:truth:1.0.1'
    
* Create a Test Model where the function will be which need to be tested
           

            public class TestModel {
                public TestModel() {
                }
            
                public boolean checkName(String name) {
                    if (name.isEmpty())
                        return false;
                    return true;
                }
            
                public boolean checkPrice(String price) {
                    if (price.isEmpty() || Integer.parseInt(price) == 0) {
                        return false;
                    }
                    return true;
                }
            
                public boolean checkFileUri(Uri uri) {
                    if (uri == null)
                        return false;
                    return true;
                }
            
            }


* Generate Test class pressing ALT + INSERT

![junit1](https://github.com/abdulmukit98/techshopJU/blob/admin/images/junit1.PNG)


