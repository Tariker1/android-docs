---
description: >-
  This section documents the APIs you can use to collect specific details in
  your bug reports from your QA team, internal testers, or beta testers on your
  Android apps.
---

# Extended Bug Report for Android

### What is an Extended Bug Report?

Free-form comments from reporters can be time-consuming to read through when triaging bugs. The Extended Bug Report standardizes all of your bug reports with additional fields that are commonly used by QA and technical beta testers: steps to reproduce the bug, actual results, and expected results.

<figure><img src="../../.gitbook/assets/image (42).png" alt=""><figcaption></figcaption></figure>

If enabled, the Extended Bug Report adds a second step to the bug reporting flow that your testers experience in your app.

<figure><img src="../../.gitbook/assets/image (15).png" alt=""><figcaption><p><br><em>The Extended Bug Report includes additional fields for your testers to complete when sending reports.</em></p></figcaption></figure>

### Enabling the Extended Bug Report

By default, the Extended Bug Report mode is disabled. When enabling the Extended Bug Report, you can set whether the additional fields are required or optional.

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
BugReporting.setExtendedBugReportState(ExtendedBugReport.State.ENABLED_WITH_REQUIRED_FIELDS)
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
BugReporting.setExtendedBugReportState(ExtendedBugReport.State.ENABLED_WITH_REQUIRED_FIELDS);
```
{% endcode %}
{% endtab %}
{% endtabs %}

Here are the possible modes you can set for Extended Bug Reports.

{% tabs %}
{% tab title="Android" %}
{% code overflow="wrap" %}
```java
//Disable extended bug report mode
ExtendedBugReport.State.DISABLED
//Enable extended bug report mode and make all additional fields required 
ExtendedBugReport.State.ENABLED_WITH_REQUIRED_FIELDS
//Enable extended bug report mode and make all additional fields optional
ExtendedBugReport.State.ENABLED_WITH_OPTIONAL_FIELDS
```
{% endcode %}
{% endtab %}
{% endtabs %}

#### Override Placeholder Values

You can also override each placeholder within the Extended Bug Reports using the following method.

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
Luciq.setExtendedBugReportHints("Hint1", "Hint2", "Hint3")
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
Luciq.setExtendedBugReportHints("Hint1", "Hint2", "Hint3");
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Passing `null` as one of the parameters will not affect in modifying the original placeholder.
{% endhint %}
