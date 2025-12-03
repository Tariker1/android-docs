---
description: >-
  Described here is how to disable or enable the feature requests for your
  Android app.
---

# Disabling/Enabling Feature Requests

You can completely prevent any feature request related features from displaying by disabling it using the API below.

{% tabs %}
{% tab title="Java" %}
{% code overflow="wrap" %}
```java
//Enable
FeatureRequests.setState(Feature.State.ENABLED);

//Disable
FeatureRequests.setState(Feature.State.DISABLED);
```
{% endcode %}
{% endtab %}

{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
//Enable
FeatureRequests.setState(Feature.State.ENABLED)

//Disable
FeatureRequests.setState(Feature.State.DISABLED)
```
{% endcode %}
{% endtab %}
{% endtabs %}
