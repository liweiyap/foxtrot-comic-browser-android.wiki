# CalendarView

## Android's built-in `CalendarView`

* See official documentation [here](https://developer.android.com/reference/android/widget/CalendarView). Extends `FrameLayout`.
* See the upvoted comment [here](https://stackoverflow.com/questions/41837100/how-to-highlight-multiple-dates-in-android-calendarview):

> `CalendarView` does not support *highlighting of multiple dates*, since the point of `CalendarView` is to allow the user to choose a date.

## `MaterialDatePicker` from Material Components

* See official documentation [here](https://material.io/components/date-pickers/android#using-date-pickers). Extends `DialogFragment`.
* Also does not seem to support highlighting of multiple dates.
* However, useful for design tips. (See [here](https://material.io/components/date-pickers#mobile-pickers).)

## [`com.haibin.calendarview`](https://github.com/huanghaibin-dev/CalendarView) (7.7k stars on GitHub)

* Extends `FrameLayout`.
* I can't get Android Studio to recognise it.

```
Execution failed for task ':app:checkDebugAarMetadata'.
> Could not resolve all files for configuration ':app:debugRuntimeClasspath'.
   > Could not find com.haibin:calendarview:3.7.1.
     Searched in the following locations:
       - https://dl.google.com/dl/android/maven2/com/haibin/calendarview/3.7.1/calendarview-3.7.1.pom
       - https://repo.maven.apache.org/maven2/com/haibin/calendarview/3.7.1/calendarview-3.7.1.pom
       - https://jitpack.io/com/haibin/calendarview/3.7.1/calendarview-3.7.1.pom
     Required by:
         project :app

Possible solution:
 - Declare repository providing the artifact, see the documentation at https://docs.gradle.org/current/userguide/declaring_repositories.html
```

Is it because this is missing?

```
<dependency>
  <groupId>com.haibin</groupId>
  <artifactId>calendarview</artifactId>
  <version>3.7.0</version>
  <type>pom</type>
</dependency>
```

Or perhaps the `proguard-rules` also have to be specified for the Debug build variant.

## [`com.prolificinteractive.materialcalendarview.MaterialCalendarView`](https://github.com/prolificinteractive/material-calendarview) (5.7k stars on GitHub)

* Extends `ViewGroup`.
* For a list of examples, run the [sample app](https://github.com/prolificinteractive/material-calendarview/tree/master/sample).
* [Does not support year view.](https://github.com/prolificinteractive/material-calendarview/issues/624)

## [`com.kizitonwose.calendarview.CalendarView`](https://github.com/kizitonwose/CalendarView) (2.6k stars on GitHub)

* Extends `RecyclerView`.
* For a list of examples, run the [sample app](https://github.com/kizitonwose/CalendarView/tree/master/sample).
* [Lead author says year scroll or selection is possible, but I can't find it in the examples.](https://github.com/kizitonwose/CalendarView/issues/270)