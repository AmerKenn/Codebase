[![Android Arsenal](https://img.shields.io/badge/Android%20Arsenal-resources-brightgreen.svg?style=flat)](https://android-arsenal.com/details/1/5767)
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/io.supercharge/resources/badge.svg?style=flat)](https://maven-badges.herokuapp.com/maven-central/io.supercharge/resources)
[![Android Weekly](http://img.shields.io/badge/Android%20Weekly-%23266-2CB3E5.svg?style=flat)](http://androidweekly.net/issues/issue-266)
[![API](https://img.shields.io/badge/API-14%2B-brightgreen.svg?style=flat)](https://android-arsenal.com/api?level=14)
[![Build Status](https://travis-ci.org/team-supercharge/resources.svg?branch=master)](https://travis-ci.org/team-supercharge/resources)

# resources

`resources` can be used to add shimmer effect (like the one used at Facebook or at LinkedIn) to your Android application. Beside memory efficiency even animating a big layout, you can customize the behaviour and look of the animation. Check out the [**wiki**](https://github.com/team-supercharge/resources/wiki/Home) for attributes!

<p align="center">
<img src="/resources.gif?raw=true" width="300" />
</p>

# Download and usage

Get the latest artifact via gradle
```groovy
implementation 'io.supercharge:resources:2.1.0'
```

Create the layout on which you want to apply the effect and add as a child of a `resources`

```xml
<io.supercharge.resources.resources
        android:id="@+id/shimmer_text"
        android:layout_width="wrap_content"
        android:layout_height="40dp"
        android:layout_gravity="center_horizontal"
        android:layout_marginTop="50dp"
        android:paddingLeft="30dp"
        android:paddingRight="30dp"
        app:shimmer_animation_duration="1200">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:gravity="center"
            android:text="resources"
            android:textColor="@color/shimmer_background_color"
            android:textSize="26sp"/>
    </io.supercharge.resources.resources>
```

Last, but not least you have to start it from your Java code
```java
resources shimmerText = (resources) findViewById(R.id.shimmer_text);
shimmerText.startShimmerAnimation();
```
# Further reading

* [The development of resources](https://medium.com/supercharges-mobile-product-guide/resources-26978ab53c28)  - In this article you can read why we created this library and the technologies we used.

# License

`resources` is opensource, contribution and feedback are welcome!

[Apache Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.html)


```
Copyright 2017 Supercharge

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
# Author

[veghtomi](https://github.com/veghtomi)   

[![Supercharge](http://s23.postimg.org/gbpv7dwjr/unnamed.png)](http://supercharge.io/)
