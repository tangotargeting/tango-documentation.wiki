We discussed in the previous section about when the Specific Dates campaigns are useful. Considering the same idea, let's say we want a campaign for a restaurant with a daily *Menu of the Day* for every week day. Suppose the campaign should run for a whole month. Real-time campaigns are obviously not so easy to implement as it would mean about 20 separate campaigns and we lose the benefit of having aggregated insights. The latter can be fixed with a Specific Dates campaign, but we still have to add 20 individual dates.

We can se the pattern for this scenario. Every day of the week from Monday to Friday repeated every week from a starting date until an ending date. This can be easily solved with a Recurrent campaign.

To start creating a recurrent campaign go to your Tango account and select the *Campaigns* tab in the left side menu. Press on **New Campaign** and select a platform you want to create the campaign for. Then simply choose **Scheduled Campaign**. On the next page input the title of the campaign and choose **Send repeatedly**. A container will expand where you can define the recurrence pattern.

![Recurrent campaign details](https://raw.githubusercontent.com/tangotargeting/tango-documentation/master/recurrent%20campaign%20details.png)

Start by setting the campaign's start and end by choosing dates for the *Starting* field at the top of the form and *Ending* at the bottom. There are three types of repetition that behave in the following manner:

* Repeat daily
    * Each day is considered active, meaning;
    * Every day between *Starting* date and *Ending* date the user will be presented the campaign's message at the best time in the defined hour interval.
* Repeat weekly
    * The days with a blue background are chosen as active;
    * On each of the active days a the user will be presented the campaign's message;
    * At least one day of the week must be selected.
* Repeat monthly
    * The days with a blue background are chosen as active;
    * On each of the active days a the user will be presented the campaign's message;
    * If no day is selected, the current month day will be selected by default;
    * The repeating interval is one month;
    * If 31 is selected and the next month has 30 days, then the next month 30th will be the active day. This will preserve to the following month, meaning it will not come back to 31st again. 

Once the repeating pattern is defined follow the next steps covered in [[Creating a campaign]].

◀ [[Specific dates]] | [[Location campaigns]] ▶