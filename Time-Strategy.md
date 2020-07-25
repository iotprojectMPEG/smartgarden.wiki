### General info
This strategy behaves similarly to the [generic control strategies](https://github.com/iotprojectMPEG/mainproject/wiki/Control-Strategies). The difference are:
* It is executed once a week instead of every day.
* It is executed at noon instead of during irrigation hours.

### Purpose
The purpose of this strategy is to permanently reschedule irrigation hours on catalog according to past irrigations. It is supposed to gradually shift irrigation hours when transitioning from a season to another, since dawn and sunset moments vary over the year.