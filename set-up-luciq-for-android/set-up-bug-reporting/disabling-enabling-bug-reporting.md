---
description: This section covers how to disable and enable bug reporting on Android.
---

# Disabling/Enabling Bug Reporting

When your users invoke the SDK, a popup appears with default Prompt Options for them to "Report a bug" (submit a bug), "Suggest an improvement" (send you feedback), or "Ask a question" (send you a chat).

These options can be disabled or enabled separately. When only a single option is enabled, it becomes the default invocation mode and the Prompt Options menu doesn't appear.

The below API completely disables all forms of bug, improvement, and question reports.

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
BugReporting.setState(Feature.State.DISABLED)
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
BugReporting.setState(Feature.State.DISABLED);
```
{% endcode %}
{% endtab %}
{% endtabs %}

You can also specify whether to show any of the Report a bug, Suggest an improvement, Ask a question options, or all using this API:

{% tabs %}
{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
BugReporting.setReportTypes(BugReporting.ReportType.BUG, BugReporting.ReportType.FEEDBACK, BugReporting.ReportType.QUESTION)
```
{% endcode %}
{% endtab %}

{% tab title="Java" %}
{% code overflow="wrap" %}
```java
BugReporting.setReportTypes(BugReporting.ReportType.BUG, BugReporting.ReportType.FEEDBACK, BugReporting.ReportType.QUESTION);
```
{% endcode %}
{% endtab %}
{% endtabs %}

By default, all three options are enabled if they are available in your current **plan**.
