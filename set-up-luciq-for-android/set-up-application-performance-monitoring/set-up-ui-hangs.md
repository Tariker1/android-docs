---
description: This page helps you get started with Luciq's UI hangs monitoring on Android
icon: pause
---

# Set up UI Hangs

Luciq automatically captures any UI hangs happening in your app. A hang is when the app isn't responding to the user's input for more than **250 ms**.

The SDK automatically groups and aggregates data based on the **screen name**, which is the name of your `Activity` class. A visit starts when `onActivityResumed()` is called and ends when `onActivityPaused()` is called. Screen visits are referred to as Auto UI Traces. You can create Custom UI Traces as explained [here](set-up-ui-hangs.md#custom-ui-traces).

For every screen visit, the SDK reports the duration percentage during which the user encountered UI hangs. Let's take an example:

* A user visits your home screen and stays there for 10000 ms.
* During this screen visit, they encountered three hang incidents. The first one lasted 250 ms, the second one lasted 300 ms, and the last one lasted 400 ms. Tho accumulative hang duration for this screen visit is `250+300+400=950 ms`. That means the hang % is `950 / 10000 = 9.5%`.

***

### Custom UI Traces

In case you are looking for more control over how occurrences are grouped, you can create your own groups with custom names by leveraging the relevant start and stop APIs. It is worth mention that:

* You can run only **one** custom UI trace at a given time; a trace must be ended before a new one can be started.
* The SDK will end any occurrence that wasn't explicitly ended via the end API.

#### Start Custom UI Trace

You can use the API below to mark the start of a UI trace occurrence. It takes as input a trace name that we use to aggregate the data of relevant occurrences together on your dashboard. Please note the following:

* Trace **name** can be up to **150 characters**. Any extra characters are truncated.
* Trace name can't be nil or an empty string.
* Avoid adding any of these special characters \[, (, ), =, {, }, <, >, /, , ] (commas not included) as they will be replaced with \_.
* Starting a new trace has to be done after initializing the SDK.

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
// Start UI Trace
APM.startUITrace("name")
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
// Start UI Trace
APM.startUITrace("name");
```
{% endcode %}
{% endtab %}
{% endtabs %}

#### End Custom UI Trace

Use the API below to end the trace occurrence that you have already started:

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
// End UI Trace
APM.endUITrace()
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
// End UI Trace
APM.endUITrace();
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Please note that Custom UI Traces do not interfere with Automatic UI Traces, both can run in parallel.
{% endhint %}
