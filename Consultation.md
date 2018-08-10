Hi Viven ,

Please find below my comments in Brown to your queries.

Regards
Ritu Sharma
Advanced Analytics


From: Viven Asthana 
Sent: 24 May 2018 12:23
To: Pallavi Gurjar
Cc: Amitkumar Phate; Arundhati Kshirsagar; Preeti K Tiwari; Sovan Majumdar; Maurice Masih; Aparna Bajaj; Sukanta Pal; Adhip Wali; Brijesh Goyal
Subject: RE: Association Products - Value format

Hi Pallavi , 

Thanks for the data. Needed a few clarifications with regards to the data that was shared

1)	There seems to be a large difference in the numbers( Support, Baskets) for HPC category i.e. Personal Wash & Laundry Detergents v/s Staples & Food.
The support value represents in how transaction out of the total ,the combination of product is purchased. The value for Staples & Food items is low as no pattern of products purchased together could be found keeping high support and hence the values are lower whereas in case of Personal Wash and Laundry detergents the associated products being bought together was easily reflected .

2)	These details are provided for large basket items i.e. Items more than 2 in the basket , since the main criteria for running this exercise is creating combo’s , can we also have a greater drill down to individual brick level  i.e. Brand Brick level for 2/3 items ( for eg Red Label – TEA PACKED LEAF & GOOD DAY – COOKIES)
Yes, it is possible to drill down to individual brick level which we had already tried . But reducing the
number of items also affect the confidence value and going below a threshold value is not suggested.
Wherever possible, rules with minimum number of items are provided in the shared excel sheet .   
                
3)	We had also requested a brick correlation sheet which would give a break up of Bricks along with top associated bricks as a reference for categories . The Example is attached in the work sheet I had shared ( sharing again for your reference ) .
The association analysis gives rules for products which are frequently bought together at aggregated level .
For e.g – if the rule is -  {Coffee, Biscuits, Personal wash =>Utensil Cleaner}   then the confidence value is calculated basis transactions in which all 4 items are purchased together  out of baskets wherever Utensil Cleanser is bought and not for individual item.
Therefore, confidence for each item cannot be generated . 
Instead , if you want we can provide frequent item sets as was given for some bricks at PAN India level.


Can we have a quick meeting to discuss the data . We will share the same with categories for their inputs. 

Regards ,
Viven

From: Pallavi Gurjar 
Sent: 23 May 2018 19:23
To: Viven Asthana <Viven.Asthana@ril.com>
Cc: Amitkumar Phate <Amitkumar.Phate@ril.com>; Arundhati Kshirsagar <Arundhati.Kshirsagar@ril.com>; Preeti K Tiwari <Preeti.K.Tiwari@ril.com>; Sovan Majumdar <Sovan.Majumdar@ril.com>; Maurice Masih <Maurice.Masih@ril.com>; Aparna Bajaj <Aparna.Bajaj@ril.com>; Sukanta Pal <Sukanta.Pal@ril.com>; Adhip Wali <Adhip.Wali@ril.com>; Brijesh Goyal <Brijesh.Goyal@ril.com>
Subject: RE: Association Products - Value format

Hi Viven,

We are done with the Association Analysis for the below mentioned bricks / bricks + brands combinations for Overall & Maharashtra.

Also, sending the results for a few bricks from NCR region.

Please note, for some bricks in PAN India, Association analysis wasn’t working as there was no pattern of products being purchased together. For such cases, we have provided frequency based results. 
For eg: For Brick A, assessed what is the frequency of other bricks when Brick A is purchased.

For Brand-Brick combinations, it was observed that for many brand – brick combinations, rules could not be made as the pattern was seen to be very scanty.
Hence, this analysis is done only for brand-bricks combinations that had some pattern. Would request you to use the results with caution for those where no. of baskets is less than 40.

Do let me know your feedback. 

Regards,
Pallavi
PS - Will be sharing the results for top 5 bricks for other regions by Monday, 28th May.

From: Viven Asthana 
Sent: 16 May 2018 09:54
To: Pallavi Gurjar
Cc: Amitkumar Phate; Arundhati Kshirsagar; Preeti K Tiwari; Sovan Majumdar; Maurice Masih; Aparna Bajaj; Sukanta Pal; Adhip Wali; Brijesh Goyal
Subject: RE: Association Products - Value format

Hi , 


Would be great if you could consider the below mentioned categories since beverages category is not being represented in  the earlier brick selection .Have made a few changes also to the current selection  .

Overall	Maharashtra
LAUNDRY DETERGENTS	SUNFLOWER OIL
SUNFLOWER OIL	LAUNDRY DETERGENTS
PERSONAL WASH	PERSONAL WASH
BASMATI RICE	BASMATI RICE
CHOCOLATES	ATTA
TEA PACKED LEAF	TEA PACKED LEAF

ATTA	COLA




From: Pallavi Gurjar 
Sent: 15 May 2018 18:30
To: Viven Asthana <Viven.Asthana@ril.com>
Cc: Amitkumar Phate <Amitkumar.Phate@ril.com>; Arundhati Kshirsagar <Arundhati.Kshirsagar@ril.com>; Preeti K Tiwari <Preeti.K.Tiwari@ril.com>; Sovan Majumdar <Sovan.Majumdar@ril.com>; Maurice Masih <Maurice.Masih@ril.com>; Aparna Bajaj <Aparna.Bajaj@ril.com>; Sukanta Pal <Sukanta.Pal@ril.com>; Adhip Wali <Adhip.Wali@ril.com>; Brijesh Goyal <Brijesh.Goyal@ril.com>
Subject: RE: Association Products - Value format

Hi Viven,

I meant to do for top 5 bricks , all categories included. 
Top 5 per category will be too much to interpret and implement. You may however suggest in case you need the analysis for any additional brick.

Right now, we will be focusing on the following bricks. Fresh Fruits & Vegetables are excluded – 

Overall	Maharashtra
LAUNDRY DETERGENTS	SUNFLOWER OIL
SUNFLOWER OIL	LAUNDRY DETERGENTS
PERSONAL WASH	PERSONAL WASH
BASMATI RICE	BASMATI RICE
CHOCOLATES	RAW RICE



Regards,
Pallavi

From: Viven Asthana 
Sent: 15 May 2018 17:06
To: Pallavi Gurjar
Cc: Amitkumar Phate; Arundhati Kshirsagar; Preeti K Tiwari; Sovan Majumdar; Maurice Masih; Aparna Bajaj; Sukanta Pal; Adhip Wali; Brijesh Goyal
Subject: RE: Association Products - Value format

Hi Pallavi , 

Are you saying top 5 bricks (all categories included) or Top 5 bricks per category i.e Food , HPC & Staples .

Regards ,
Viven



From: Pallavi Gurjar 
Sent: 15 May 2018 15:52
To: Viven Asthana <Viven.Asthana@ril.com>
Cc: Amitkumar Phate <Amitkumar.Phate@ril.com>; Arundhati Kshirsagar <Arundhati.Kshirsagar@ril.com>; Preeti K Tiwari <Preeti.K.Tiwari@ril.com>; Sovan Majumdar <Sovan.Majumdar@ril.com>; Maurice Masih <Maurice.Masih@ril.com>; Aparna Bajaj <Aparna.Bajaj@ril.com>; Sukanta Pal <Sukanta.Pal@ril.com>; Adhip Wali <Adhip.Wali@ril.com>
Subject: RE: Association Products - Value format

Hi Viven,

We will be sharing the Association analysis results of top 5 bricks for Overall & Maharashtra latest by Tuesday, 22nd May.

Will proceed with the next 5 bricks and top 10 bricks of other states once you are fine with the sent results.

Hope that is fine.

Regards,
Pallavi

From: Viven Asthana 
Sent: 15 May 2018 10:53
To: Adhip Wali
Cc: Amitkumar Phate; Arundhati Kshirsagar; Preeti K Tiwari; Sovan Majumdar; Maurice Masih; Pallavi Gurjar; Aparna Bajaj; Sukanta Pal
Subject: RE: Association Products - Value format

Hi Adhip , 

When can we see a first cut for the Association Rules exercise .

Regards ,
Viven


From: Adhip Wali 
Sent: 07 May 2018 08:39
To: Viven Asthana <Viven.Asthana@ril.com>
Cc: Amitkumar Phate <Amitkumar.Phate@ril.com>; Arundhati Kshirsagar <Arundhati.Kshirsagar@ril.com>; Preeti K Tiwari <Preeti.K.Tiwari@ril.com>; Sovan Majumdar <Sovan.Majumdar@ril.com>; Maurice Masih <Maurice.Masih@ril.com>; Pallavi Gurjar <Pallavi.Gurjar@ril.com>; Aparna Bajaj <Aparna.Bajaj@ril.com>; Sukanta Pal <Sukanta.Pal@ril.com>
Subject: RE: Association Products - Value format

Second half tomorrow. 3:30 PM works for us. 


Regards,
Adhip A Wali

On 7 May 2018 at 8:24:55 AM IST, Viven Asthana <Viven.Asthana@ril.com> wrote:
Hi Adhip , 
 
Please let me know when we can meet to discuss the association rules . 
 
Regard ,
Viven
 
 
From: Viven Asthana 
Sent: 02 May 2018 10:22
To: Adhip Wali <Adhip.Wali@ril.com>
Cc: Sukanta Pal <Sukanta.Pal@ril.com>; Aparna Bajaj <Aparna.Bajaj@ril.com>; Amitkumar Phate <Amitkumar.Phate@ril.com>; Maurice Masih <Maurice.Masih@ril.com>; Preeti K Tiwari <Preeti.K.Tiwari@ril.com>; Arundhati Kshirsagar <arundhati.kshirsagar@ril.com>; Sovan Majumdar <sovan.majumdar@ril.com>
Subject: RE: Association Products - Value format
 
Great , will help us a lot 
 
Let me know what time is convenient for you tom .
 
We can discuss the association rules then . 
 
Regards ,
Viven
 
From: Adhip Wali 
Sent: 02 May 2018 10:20
To: Viven Asthana <Viven.Asthana@ril.com>
Cc: Sukanta Pal <Sukanta.Pal@ril.com>; Aparna Bajaj <Aparna.Bajaj@ril.com>; Amitkumar Phate <Amitkumar.Phate@ril.com>; Maurice Masih <Maurice.Masih@ril.com>; Preeti K Tiwari <Preeti.K.Tiwari@ril.com>; Arundhati Kshirsagar <Arundhati.Kshirsagar@ril.com>; Sovan Majumdar <Sovan.Majumdar@ril.com>
Subject: RE: Association Products - Value format
 
Hey Viven, 
We have already done a lot of stuff around association.  
 
Let’s set up sometime tomorrow in the 2nd half to discuss this so that we can narrow down the ask to more specific details.  
 
 
Regards,
Adhip A Wali
 
From: Viven Asthana 
Sent: 27 April 2018 17:18
To: Adhip Wali; Preeti K Tiwari; Maurice Masih
Cc: Sukanta Pal; Aparna Bajaj; Amitkumar Phate; Arundhati Kshirsagar
Subject: Association Products - Value format
 
Hi Adhip , 
 
In order to create combo’s which can be targeted to customers in E-grocery we needed some help in getting data which provides the greatest correlation between customers basket buying behaviours . Hence we will be using certain specific rules to pull out data for customers which is 
 
1)      Brick Level – For example If a customer purchases articles from a particular brick  , what brick also features in the brick with highest probability
2)      Brand Brick Level – Top selling 5 articles on a brand brick level along with which corresponding brand brick level features in the same basket . 
 
A more thorough example has been provided in the excel for your reference . Initially we will need the data pan India for a 12 month basis . I understand the time frame  could be very heavy so we can have a discussion on what timeframe can we look at . 
 
If the second report will take a longer period of time , would request the brick level report first post which we can pull the brand brick level data . Once the data is pulled out , we will probably have to deep dive to a state level to pull out key article combinations ( Mumbai – Society Tea & Sunday Oil etc)
 
For any further clarification , please let me know and we can have a discussion about the same . 
 
Regards ,
Viven
 
