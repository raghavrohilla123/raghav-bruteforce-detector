# 🛡️ Brute Force Detection System (Splunk) – Raghav Rohilla

## 📌 Overview

This project simulates SSH brute force attacks and detects suspicious login activity using Splunk. It focuses on identifying repeated failed login attempts and potential account compromise scenarios.

## 🔍 Detection Logic

* Multiple failed login attempts from same IP
* Login success after multiple failures (possible compromise)
* High frequency login attempts within short time

## 🧰 Tools Used

* Splunk
* Log simulation

## 📊 Features

* Failed login detection by IP
* Alert generation for suspicious activity
* Dashboard visualization of attack patterns

## ⚠️ Limitations

* Based on simulated logs
* Threshold-based detection (can produce false positives)

## 🚀 Improvements Added by Me

* Added detection for success after multiple failures
* Customized logs for realistic attack simulation
* Improved threshold-based detection logic
