![Steps for creating a campaign](https://raw.githubusercontent.com/tangotargeting/tango-documentation/master/steps%20for%20creating%20a%20campaign.png)

In this section we will walk you through the process of creating a campaign. 

Suppose Penguin Airlines has 50% discounts for all destinations on its 5th Anniversary Celebration. The goal of the campaign is to send a real time message (push notification) to all users to inform them about this special offer and allow them to quickly book flights.

To create a campaign the **Campaigns** tab in the left side menu must be selected. Once we are there we will press the blue button in the top right corner labeled *New Campaign*.

### Type

The first step in creating a campaign is to determine its type. In the image below is represented what we see in the Tango Console. 

![Create Campaign Step 1 (Type)](https://raw.githubusercontent.com/tangotargeting/tango-documentation/master/create%20campaign%20step%20type.png)

Following this section are details for each campaign type. For this scenario we will create a **Scheduled Campaign** which is at the top of the list.

### Details

The next thing we'll see is a screen were we will add some details about our campaign.

![Create Campaign Step 2 (Details)](https://raw.githubusercontent.com/tangotargeting/tango-documentation/master/create%20campaign%20step%20details.png)

Apart from specifying the campaign name, this step is the only one that differs for each campaign type. Every campaign must have a name for easy identification. Thus, the name must be unique. We will call ours **5th Anniversary Celebration Discount**. 

We chose to create a scheduled campaign, but now we are given three options. We said we want to send the our offer in real time, meaning we want a push notification, so we will choose to **Send immediately**. For more on real-time campaigns check [[Real-time campaigns]] page. The other two options are discussed in [[Scheduled campaigns]] and [[Recurrent campaigns]].

### Content (The Message)

Scrolling down and clicking the **Continue** button will take us to the screen where we will build the content presented to the user when the notification is received.

![Create Campaign Step 3 (Content)](https://raw.githubusercontent.com/tangotargeting/tango-documentation/master/create%20campaign%20step%20content.

Let's add a title the title "Celebrate Penguin Airlines" and a body that describes the offer. Also, we must add the primary action. In our case it will take the user to the home page of Penguin Airlines website where the user can start booking flights and find additional information about the offer. We could add a secondary action that could open another web page with other ways to benefit of the offer, like becoming a member.

It is also a good idea to add an image with the company logo (maybe with some fireworks in this case) for a stronger impact on the user. 

Now that we have our content built, lets move to the next step.

### Specifics

![Create campaign Step 3 (Specifics)](https://raw.githubusercontent.com/tangotargeting/tango-documentation/master/create%20campaign%20step%20specifics.png)

Here we have some rules for displaying the message, such as how many devices should receive the message or the maximum displays for each device, etc. Most probably, we will rarely use these rules but it is good to know them if we have some limitations for our campaign. For instance, if we had only 1000 discounts available, we could set the *Device limit* to 1000.

We are happy with the default values as we want our campaign to reach as many customers as possible, so we will simply move on to the next step.