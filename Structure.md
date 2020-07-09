**yebo!** was built on a hierarchy that enables users to have yearbooks for multiple years across multiple institutions. There are two main ways to look at the structure of **yebo!**: from a user's perspective and from the **yebo!** database perspective.


***

# User Structure
## yebo! Profile
Your yebo! profile is your very own account that lets you connect with all your classmates! When you click on a user's yebo! profile, you can see the following:
* Name
* Bio
* Profile Picture
* Educational History

![yebo! Profile](https://github.com/yebo-app/resources/blob/master/Graphics/yebo_profile.png)

### Name
This is the name that was provided by the user when setting up their account.
### Bio
This is a quick excerpt where the user can tell others about themselves.
### Profile Picture
This is a picture that the user uploads that will be associated with that user's activity. Note that profile pictures are separate from yearbook pictures.
### Educational History
This is a list of schools that the user has attended. This list also links to the user's yearbook profile for each year they were in an educational institution.

# yebo! Database Structure
## Insitution
An Institution is a school that exists in our database. A school is defined by its location (city, state) and the year it was founded. Each school can also have its own profile image. Users can submit a request for an institution to be added to our database using the button available on the institutions page. Once the request is approved by our admin team, the institution will appear on our database.

## Institution Years
When an Institution is added to our database, we automatically create "Institution Years", starting from the founding year of the institution to the present year. An "Institution Year" represents each school year that has occurred at the Institution, and is analagous to the yearbook for that year.

## Institution Year Profile
Under each "Institution Year", there will be a list of "Institution Year Profiles". These are the profiles of yebo! users specific to the "Institution Year" that were enrolled in the respective "Institution". Under an "Insitution Year Profile", yebo! users can "sign" a profile. If the "Institution Year Profile" is your own, you will be able to upload an image of yourself (representative of a yearbook picture) and write a "quote" under that year (much like a senior quote).