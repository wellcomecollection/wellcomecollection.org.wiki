# Feature Flags

## Managing feature flags

Feature flags are created and controlled from within Prismic and make use of two content types, 'Feature Cohorts' and 'Feature Flags'.

### Feature Cohorts

Feature cohorts are a way of splitting users into different groups. Feature flags can then make use of these groups to determine whether its members have features enabled or disabled.

N.B. Currently the only way for a user to become a member of one of the cohorts is to set a cookie on their machine, which can be done from the /flags page.



#### Creating a new cohort

1. From the Prismic dashboard, select the Wellcome Collection Project 
2. On the next screen click the 'New' button
3. Search for and then click on 'Feature cohort'
4. Enter a name and description for the cohort
5. Then click save, then publish and publish immediately

### Feature Flags

Feature flags are used to determine whether a particular feature is enabled or disabled for a particular group.


#### Creating feature flags

1. From the Prismic dashboard, select the Wellcome Collection Project 
2. On the next screen click the 'New' button
3. Search for and then click on 'Feature flag'
4. Enter a name and description for the flag
5. Click select link to add a chort and then choose whether the flag should be on or off
6. Click 'add .. and repeat step 5, if you wish to add more cohorts
7. Finally, click save, then publish and publish immediately

## Using feature flags

It's best to wrap feature flags around the minimum amount of code required to hide the feature from the user

### Use in modules



### Use in views



### Use in client side javascript

