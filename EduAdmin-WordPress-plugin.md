##Installation
To get the latest official version of the plugin, you can download it from [this link](http://ws10.multinet.se/edu-plugin/update.php).

Otherwise you can download a version here from [GitHub](https://github.com/MultinetInteractive/EduAdmin-WordPress/releases/latest)


In WordPress, you have to be an **administrator** so you have access to  the **Plugins**-menu.

So, click **Plugins** and then **Upload plugin**, and then upload the zip-file that you downloaded.

(We only give support on the official **unmodified** plugin)

##Configuration
The first thing you want to do is go to **EduAdmin** and then **Api Authentication**.

Here you must enter the API-key that you've receieved from our [EduAdmin-support](http://support.eduadmin.se/support/login), and then click **Save**.

Second thing to do is, go to **[[General settings|general-settings]]**, where we will setup some things to make the rewriting and everything work.

Under the settings group **Rewrite-settings**, we need to enter a folder-name that the plugin uses to create it's URLs for all the courses and other pages.

You can also see all the shortcodes that our plugin uses to create the pages required by the plugin.

These are some required pages to make the plugin work at all:

- [[List view-page|listview-settings]] (Page that lists courses/events)
- [[Detail view-page|detailview-settings]] (**Required**, Page that shows the detailed information about a course)
- [[Booking-page|bookingpage-settings]] (**Required**, The form where you fill in all customer and participant details)
- [[Thank you-page|thankyou-page]] (**Required**, The landing page where the customer lands after they've completed their booking)
- [[Login-page|login-page]] (*Optional*, if you use logins the customer can login and check their previous bookings)

##List view-settings
Here's a couple of settings you can use to customize the list experience. *(All settings does not apply to all views)*

You can choose if you want to use course images, if upcoming dates should be shown, where the course is held, and so on..

You also get the possibility to setup what filters you want to provide your customers with, so they can search for a specific course!

##Detail view-settings
If you're not making a [[custom layout|custom-template]], you can choose between our two basic templates.

We have a *single column* and a *dual column* layout

You can also choose if you want to group the event-list by where it's held and if the course information should contain headers to show which field it's fetched from in [EduAdmin](http://www.eduadmin.se)

##Booking view-settings
First of we need to select which customer group we want the new customers to be saved in. Most of our customers usually have a special sub category for web customers, so they can tell their customers apart.

You can select if you want to use login (which forces people to login before they can book anything).

You have to choose which currency that is used (We don't do currency conversion, so select the same currency that is used in EduAdmin)

If you have any terms and conditions that you want your users to read, you can place a link to them here.

We also have the possiblity to run custom code after a booking have gone through, in case you want to add ecommerce-tracking in [Kundgenerator](http://www.kundgenerator.se) or [Google Analytics](https://www.google.com/intl/en/analytics/#?modal_active=none).

##Translation
As standard, all text is in english, but you can translate this into another language as well.

Currently we only support a single language to be used. [#28 Support for multiple languages](https://github.com/MultinetInteractive/EduAdmin-WordPress/issues/28)

##Style-settings
If you need to adjust some CSS in the plugin, this is the right place.

We have built our stylsheet, so that it fits **most** themes, but not all. (*That's like impossible!*)

And if there's something that looks strange, you can easily change it here.