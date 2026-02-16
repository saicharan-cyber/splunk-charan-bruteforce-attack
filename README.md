# 🔍 Splunk Brute Force Detection Project

## Objective:
Detect multiple failed login attempts followed by successful login.

## SPL Query:

index=wineventlog EventCode=4625
| stats count by Account_Name, src_ip
| where count > 5

## Detection Logic:
If failed login attempts exceed threshold within short time,
it may indicate brute force attack.

## MITRE Mapping:
T1110 - Brute Force
