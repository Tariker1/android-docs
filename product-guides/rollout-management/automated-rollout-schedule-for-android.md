# Automated Rollout Schedule for Android

Google Play Console’s staged releases require daily manual updates to increase the percentage of users receiving the new version. With Luciq’s automated rollout schedule, you can effortlessly create a customized rollout strategy. Our system automatically updates your rollout percentage, saving you time and automating the process.

1. **Create Your App’s Rollout Schedule**: To set up your app’s rollout schedule, follow these simple steps:
   1. **Navigate to App Settings**: Access your Android app’s settings page and open the “App Store Settings” tab.
   2. **Integrate with Play Store Console (if not integrated)**: If you’re not integrated with the Play Store Console, refer to our [Store Integration Docs](https://app.gitbook.com/o/CZDQbFlEcy4BPZkMujai/s/AM8wNfllcup3GnWJ1WtW/integrations/store-integrations) for assistance.
   3.  **Find the Schedule Section**: Once integrated, you will see the schedule section in your app store settings page, click "Create Schedule"



       <figure><img src="https://files.readme.io/2782d879f98fa34eb1a7c51533e0980a9934ffc874029bf7b86344061ec316c3-automated-rollout-schedule-for-android-1.png" alt=""><figcaption></figcaption></figure>
   4.  **Specify**: the number of days and the percentage for each day to create your schedule. The initial day's percentage is based on your Play Store rollout initiation percentage. From the second day onward, the percentage will automatically update according to your schedule.



       <figure><img src="https://files.readme.io/15adb9d42886a805ef8754c5538f49fad820a3c520175d666681890ecc0294bb-automated-rollout-schedule-for-android-2.png" alt=""><figcaption></figcaption></figure>
   5.  **The schedule has been created Successfully!**



       <figure><img src="https://files.readme.io/9c4d48690ad8e45e6f6fcbc45186f5c217a277168eb36062ba1e6e7cb2df56ba-automated-rollout-schedule-for-android-3.png" alt=""><figcaption></figcaption></figure>
   6.  Now that your schedule is created, easily track your upcoming rollouts on the Release Details page. You can track your rollout percentage as well as the app health metrics schedule as your new release is being rolled out.



       <figure><img src="https://files.readme.io/f242f2b6c80d1b22f93200b664bdc36818bf61231cc5a3543782a002c4f0e2dd-automated-rollout-schedule-for-android-4.png" alt=""><figcaption></figcaption></figure>
   7. **Note**: The schedule applies to future staged rollouts initiated after the schedule creation. It will automatically apply to all future staged releases without the need to set it up with each release. Rollout percentage updates daily at 6:00 AM UTC. The schedule adapts to your Play Store rollout initiation percentage. For example, if you initiate the rollout at a different percentage, the schedule will accommodate it.\
      If you create a schedule with the screenshot above but initiate the rollout at 30%, the adjusted schedule will be as follows:
      * Day 1: 30%
      * Day 2: 50%
      * Day 3: 100%
2. **Edit Your App's Rollout Schedule**: Adjusting your rollout strategy is easy. Follow these steps to edit your app's rollout schedule:
   1. **Access Schedule**: Click the "Edit" button in the “App Store settings” tab under “Settings”
   2.  **Modify Days and Percentages**: Adjust the days and percentages as needed.



       <figure><img src="https://files.readme.io/e1586c3b541ba4ec5e3acdcb497a079d9f27442bc8b0b6f7fa8de5a178fc6a18-automated-rollout-schedule-for-android-5.png" alt=""><figcaption></figcaption></figure>
   3. **Save Changes**: Once you've made your adjustments, save the changes. The new schedule will apply to all future staged rollouts initiated after the edit.
3. **Delete Your App's Rollout Schedule**: If you need to stop the rollout schedule from applying to current and future releases, follow these steps:
   1. **Access Schedule**: Open the “App Store settings” tab under “Settings”
   2.  **Delete Schedule**: Click "Delete" to remove the schedule. Current and future releases will resume manually.



       <figure><img src="https://files.readme.io/f7fa02419dcaf7f698b8a78dee8cd55910d4c34c559c8488c7e6ae2a1e4726ab-automated-rollout-schedule-for-android-6.png" alt=""><figcaption></figcaption></figure>
4. **Update Rollout Percentage During Automated Rollout**\
   If you want to override a stage in the schedule, follow these steps:
   * Navigate to the release details page of this release
   * Simply update the percentage as desired
   *   Choose to either continue with the updated schedule or proceed with the manual rollout.



       <figure><img src="https://files.readme.io/384ceb471bdf37e44485b147d804e84d493c463ed753ecef1293acc1005c7a05-automated-rollout-schedule-for-android-7.png" alt=""><figcaption></figcaption></figure>
5.  **Update Rollout Percentage From Play Store Console During Automated Rollout**: If you update the rollout percentage from the Play Store Console during an automated rollout, follow these steps:



    1. **Schedule on Hold**
       1. Your schedule will be put on hold.
       2. You'll receive an email notifying you about the schedule being on hold.
       3. The release will continue manually.
    2. **Reactivate Schedule**
       1. To continue the automated schedule, click "Reactivate" from the dashboard, and confirm the updated schedule.

    <figure><img src="https://files.readme.io/e3ce3db5cf5e5f298d8b65cd669a3116af236f8831ed1fc6130c0bdb12e2b62a-automated-rollout-schedule-for-android-8.png" alt=""><figcaption></figcaption></figure>

<br>
