# Showing Feature Requests List

### Showing Feature Requests List

The following method can be used to display the Feature Requests page to your users. Once you display the page, your users can submit new feature requests, add comments, and up-vote other feature requests.

{% tabs %}
{% tab title="Java" %}
{% code overflow="wrap" %}
```java
FeatureRequests.show();
```
{% endcode %}
{% endtab %}

{% tab title="Kotlin" %}
{% code overflow="wrap" %}
```kotlin
FeatureRequests.show()
```
{% endcode %}
{% endtab %}
{% endtabs %}

<figure><img src="../../.gitbook/assets/image (27).png" alt=""><figcaption><p><br><em>This is what the list of in-app feature requests looks like.</em></p></figcaption></figure>

{% hint style="warning" %}
### When to Show Feature Requests

In order to get the feature requests page to show reliably, the above API should be linked with an action inside your application, such as the press of a button.
{% endhint %}
