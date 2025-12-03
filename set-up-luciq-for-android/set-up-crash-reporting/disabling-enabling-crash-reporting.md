---
description: >-
  This page details the API for disabling and enabling crash reporting for your
  Android apps.
---

# Disabling/Enabling Crash Reporting

Luciq [Crash Reporting](https://www.luciq.ai/product/crash-reporting) can be disabled with the following method. This will completely prevent any crash report from being sent to your dashboard. By default, crash reporting is enabled if it is available in your current **plan**.

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
// Enable
CrashReporting.setState(Feature.State.ENABLED)
// Disable
CrashReporting.setState(Feature.State.DISABLED)
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
// Enable
CrashReporting.setState(Feature.State.ENABLED);
// Disable
CrashReporting.setState(Feature.State.DISABLED);
```
{% endcode %}
{% endtab %}
{% endtabs %}

#### Disable ANR Crashes

By default, if Crash Reporting is enabled, Luciq captures any ANR that occurs within your app, along with the stack trace of the crash. You can disable reporting ANR Crashes using the following API.

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
CrashReporting.setAnrState(Feature.State.DISABLED)
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
CrashReporting.setAnrState(Feature.State.DISABLED);
```
{% endcode %}
{% endtab %}
{% endtabs %}

#### Enable NDK Crashes

In order to start capturing NDK crashes, you'll need to add the below dependency to your app-level gradle.

{% tabs %}
{% tab title="Gradle" %}
{% code overflow="wrap" %}
```gradle
implementation 'ai.luciq.library:luciq-ndk-crash:18.0.0'
```
{% endcode %}
{% endtab %}
{% endtabs %}

By default, NDK crash reporting is disabled. However, you can enable them using the following API.

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
CrashReporting.setNDKCrashesState(Feature.State.ENABLED)
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
CrashReporting.setNDKCrashesState(Feature.State.ENABLED);
```
{% endcode %}
{% endtab %}
{% endtabs %}
