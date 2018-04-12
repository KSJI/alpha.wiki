KSJI

PROBLEM  
	In 2016, the American Society for Metabolic and Bariatric Surgery conducted a survey of 1500 Americans to study their perception of obesity and overall health.  According to the study, 81% of those surveyed perceived obesity to be “the most serious health problem facing the nation.” [1]  The National Center for Health Statistics conducted a study in December 2017 to corroborate this perception, and found that in America, “one in three adults, and one in eleven children are obese.” [2] Obesity has been found to shorten life span by up to 14 years in extreme circumstances, and has recently been deemed a national health issue. [2][3]  Considering obesity is such a problem in America, before we began brainstorming solutions we decided to research existing solutions aimed at improving health.  
Through a simple search in the iOS App Store we found three apps with average ratings above 3.5 stars and used these as baseline solutions.  The first application, MyFitnessPal, is a self described “calorie counter” developed by Under Armour.  MyFitnessPal serves as a good tool for those who are interested in calorie counting, but makes no effort to create incentives to continue using the service nor do they reward users for meeting their goals.  The second application, Yazio, does a better job using “in-game” badges to motivate users to continue pursuing their goals, but doesn’t provide a way for users to show off their badges or personal goals.  The third application, LoseIt, is a promising application that allows users to take pictures of their food and provides calorie counts without the need for users to input values.  LoseIt also lets users set personal goals and tracks progress over time.  All three of these applications succeed in very niche markets and cater to specific users, but we see one demographic that is not represented that would not necessarily be appeased by any of these solutions.  
	Through our research, we decided to set out to create an application for the everyday person who is not interested in calorie counting, but still cares about the general balance of their diet.  We want to create an application that helps users evaluate their diet based on the colors on their plate, in addition to creating incentives through photo sharing to a timeline where other users can interact with the photos.  We think an application like this will combine the laid-back dieting strategy LoseIt employs with a motivation strategy similar to what Yazio employs, to ultimately help a new group of people reach their weight loss goals and balance their diets.  


DESIGN  
Editing Account Settings  
https://drive.google.com/open?id=1EBJZRAwCcn3wV4w0gLRX7hdZN--dG62J  
Figure 1. Flow chart of editing account settings  

Signing Up an Account  
https://drive.google.com/open?id=1EBJZRAwCcn3wV4w0gLRX7hdZN--dG62J  
Figure 2. Flow chart of signing up an account  
Resetting Password  
https://drive.google.com/open?id=1EBJZRAwCcn3wV4w0gLRX7hdZN--dG62J  
Figure 3. Flow chart of resetting password	  					
Adding a New Post  
https://drive.google.com/open?id=1EBJZRAwCcn3wV4w0gLRX7hdZN--dG62J
Figure 4. Flow chart of adding a new post  
Seeing Analysis on a Post  
https://drive.google.com/open?id=1EBJZRAwCcn3wV4w0gLRX7hdZN--dG62J
Figure 5. Flow chart of seeing analysis on a post  





Overview of Our Solution   
KSJI is a web page that is aimed to help people live a healthier lifestyle by providing an easy way for people to be more aware of their diet, which in return may help improve obesity rates. There has been research that shows a more colorful meal has more nutritional benefits, which is what we want to push people to achieve [4]. Thus inspiring KSJI - a place for user’s to upload a photo of their meal and in return receive an analysis of their photo’s color percentage. Allowing them to track their diet and hopefully begin to see some changes in their diet and weight overtime.    
	In order to plan how KSJI will be implemented, our team believed a web page is the most appropriate because of how limited our knowledge on development is. However, we also having a website, which would be a good starting place for KSJI because it could reach a wider audience since this platform is more stable and accessible than using an application, and we do not want to limit our demographics. Not to mention, websites are more accessible across different platforms and is easier to share since it is only a browser. Using a website also seems more efficient and less costly since keeping up with maintenance and support is a lot easier to do [5].  
	KSJI will begin by having the user login with their username and password. If the user does not have an account made, we will ask them to create an account, and store their name, email, weight, username, and password. We ask for their email in order to add more security by having a way for us to communicate with the user directly. For instance, if they forget their password, we want to give them a way to reset their password. We ask for the user’s weight as an option because if they desire to lose weight or gain weight, they can see their progress over time by not only seeing how different their meals are overtime, but also connect it back to their weight change as well.   
	Once the user has logged in, they will be navigated to a page of all previous posts. The user can click on each photo to be see the analysis of the colors in their meals photo. This way a user can focus on each meal separately. Otherwise, the user can add a new post by uploading a new image of their most recent meals by clicking on the on the “Add a New Post” button on the home page. In order to go back to the home page, the user can either click the back button on their computer or click on the “KSJI” title on top of the page.  
	We used a gear icon to represent the user’s account setting where they can edit the information that we stored from them easily. There is also a  “Sign Out” button next to this icon to let users log out.  







Log-In Page: 
We will require users to login this page (Figure 6) to get their history. Once the user inputs their credentials, they click the login button(Figure 6.b) and will be directed to the their main page.  If the user forgot their password, they click the “forgot password” button (Figure 6.a). And if the user does not have an account, they can click the sign-up button to go to the sign-up page (Figure 6.c). 

Figure 6. Log-In Page


















Sign-Up Page:
We require new users to create an account (Figure 7). This will help our application verify users and get individual’s history. We will ask for full name and weight to create the user’s profile as well as email, in case the user forgets their password. Lastly, we will require the user to input their username and password to login to the system.

Figure 7. Sign-Up Page



















Accept Terms Page: 
Before the user creates their account, we inform them that this website gives overviews of their meal, not calculating their amount of consumption. We give warnings that this webpage is not intended for people who have eating disorders. If the user agrees with the statement, they can click the button that they agree (Figure 8.a) and click continue button (Figure 8.b) to make an account.

Figure 8. Accept Terms Page

















Reset Password if Forgotten:
This page (Figure 9) is in case the user forgets their password. It will ask to input email and username to confirm that it is the right user. And to prevent other people to access to user’s data, we will send a link to to reset password to their email address. 

Figure 9. Reset Password if Forgotten




















Homepage
This is the main page of our application(Figure 10). This contains the overview of what user ate in the past.
Features in this page:
Overview: On the left side(Figure 10.a). This contains the history of what the user had as a meal in the past. If they put their cursor on the picture (Figure 10.b), it will give a message for user to click to view more information and when user clicks the picture, it will redirect page to the analysis page of that meal. 
Sign out: On the right side top(Figure 10.c), there is a sign out button which allow user to safely log out. And go back to the log-in page.
Upload a New Post: On the right side, there is a “Upload a New Post” button (Figure 10.d) which navigates to Figure 12.
	

Figure 10 Homepage











Look at Results:
In this page (Figure 11), user will see the analysis of the meal (Figure 11.b) with the picture of the meal (Figure 11.a). User will see the highest percentage of color to the lowest percentage of color (Figure 11.c). Based on variety of color, it will tell the rating of the meal (Figure 11.d). 

Figure 11. Look at Results

















Add a New Post: 
This page (Figure 12) will allow the user to add a new meal post. To confirm the picture, it will have preview of the chosen file. And, to provide food information, the user can record the type of meal, location, and the total calories. And on the bottom of the page, there will be a submit button to confirm that the post is now submitted and a cancel button, in case user wants to cancel the upload. Either button will navigate back the main page.

Figure 12. Add a New Post












Edit Account Settings:
On this page, the user will see their current settings. If they want to change the settings, they click on the pencil mark (Figure 13.a) and they will be able to write their new information. The user can change the status of notification by clicking the bar (Figure 13.b). Once the user is done with settings, they can click the save button (Figure 13.c).

Figure 13. Edit Account Settings


















Citations
1. Rosenthal, Raul, et al. “Obesity in America.” American Society for Metabolic and Bariatric Surgery, www.soard.org/article/S1550-7289(17)30372-6/fulltext.  
2. “Obesity Rates & Trends Overview.” Obesity Rates & Trends Overview - The State of Obesity, stateofobesity.org/obesity-rates-trends-overview/.  
3. Kitahara CM, et al. Association between Class III Obesity (BMI of 40–59 kg/m) and Mortality: A Pooled Analysis of 20 Prospective Studies. PLOS Medicine. July 8, 2014. DOI: 10.1371/journal.pmed.1001673.  
4. David Heber, Susan Bowerman; Applying Science to Changing Dietary Patterns, The Journal of Nutrition, Volume 131, Issue 11, 1 November 2001, Pages 3078S–3081S, https://doi.org/10.1093/jn/131.11.3078S  
5. Summerfield, Jason. “Mobile Website vs. Mobile App (Application) – Which Is Best for Your Organization?” HSS Web Technologies, www.hswsolutions.com/services/mobile-web-development/mobile-website-vs-apps/.  
