+++
author = "Deep Mehta"
title = "SmartBag IoT"
date = "2018-11-04"
description = "An Android companion app for an IoT hackathon prototype."
tags = ["android", "iot"]
+++

SmartBag is an IoT hackathon prototype with an Android companion app. It brings schedule and sensor information into the app: a timetable screen handles the schedule, while the daily view shows RFID item data alongside temperature and humidity.

The app uses Firebase Realtime Database listeners for RFID and weather data. As those values change, the daily view can update its item list and weather readings without reopening the screen.

**Repository:** [SmartBag IoT](https://github.com/deep-mm/SmartBag-IOT)
