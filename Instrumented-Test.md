
Instrumented test allow test case to control the life cycle and user interaction event. 

### add dependency
``` 
    testImplementation 'junit:junit:4.+'
    androidTestImplementation 'androidx.test:runner:1.4.0'
    androidTestImplementation 'androidx.test:core:1.4.0'
    androidTestImplementation 'androidx.test:rules:1.4.0'
```

### create test class
<br><br>
in AndroidTest package
<br>
![create](https://github.com/abdulmukit98/techshopJU/blob/main/images/testing/UI%201.PNG)


### Steps
* Create **ActivityTestRule** to access our Activity which is now testing
```
    @Rule
    public ActivityTestRule<MainActivity> rule = new ActivityTestRule<>(MainActivity.class);
```


