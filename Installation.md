Welcome to the installation wiki page on this page you'll learn how to efficiently install and set up the PHP script to work with your existing websites.

***


# WordPress Installation

***
In this guide, you'll learn how to install PHP on your existing webpage using [WordPress](https://wordpress.com/) software.

**Step 1.** Head over to "[https://wordpress.org/plugins/shortcodes-ultimate/](https://wordpress.org/plugins/shortcodes-ultimate/)" and download the WordPress plugin to install on your website.<br>
![Step 1 Tutorial](https://imgur.com/WtJ75tQ.png)<br>
<br>
**Step 2.** On your admin panel for WordPress head over to "**Appearances->Theme Editor**" and select the "**Functions.PHP**" on the right side of the webpage.<br>
![Step 2 Tutorial](https://imgur.com/qc8rPcl.png)<br>
![Step 2 Tutorial Extra](https://imgur.com/PP2We5t.png)<br>
<br>
**Step 3.** Copy this code below and paste it directly into a section on "**Functions.PHP**".<br>
```
// The first 'x' text is the actual webpage shortcode. The second 'y' text is for the callback function underneath.

 add_shortcode( 'edit-me-stats' , 'edit_me_stats_shortcode_callback');

// You enter your PHP code into this section under the actual callback 'y' name.

 function edit_me_stats_shortcode_callback(){
Enter_Your_PHP_Script_HERE
 }
```
