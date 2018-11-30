# Welcome to the Joomla! ChurchCal wiki!

## What is Joomla! ChurchCal?

Joomla! Churchcal is a [Joomla!](https://www.joomla.org/) module that retrieves calendar entries from a [ChurchTools](https://www.church.tools/en/home) calendar, using the [ChurchTools API](https://api.churchtools.de/), and displays them in a Joomla! module as a list of sorted calendar entries.

Joomla! Churchcal is _not_ using any iframe and it does _not_ display a classical calendar view, nor does it provide any functionality to edit the ChurchCal calendar. It simply displays a list of calendar entries.

## Features
Joomla! ChurchCal
* retrieves calendar entries from **one or more** [ChurchTools](https://www.church.tools/en/home) calendars, using the [ChurchTools API](https://api.churchtools.de/),
* and displays them either in **ascending** or **descending** order as a list of `<p>` html elements, displaying
* the weekday (Monday, Tuesday, etc.) - optionally -,
* the date and the start time, formatted according to the [PHP date](http://php.net/manual/en/function.date.php) function,
* the end time - optionally -,
* and the description of the calendar entry.
