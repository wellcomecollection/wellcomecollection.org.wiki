# Feature Flags

## Managing feature flags

Feature flags are created and controlled from within Prismic and make use of two content types, 'Feature Cohorts' and 'Feature Flags'.

### Feature Cohorts

Feature cohorts are a way of splitting users into different groups. Feature flags can then make use of these groups to determine whether its members have features enabled or disabled, or whether the flag carries a particular value for that group.

Currently the only way for a user to become permanent member of one of the cohorts is to set a cookie on their machine, which can be done from the /flags page.

It is also possible to pass the cohort in a url parameter, e.g. ?cohort=beta. This doesn't persist and needs to be done each time you request a page.

[[images/ff_page.gif]]

#### Creating a new cohort

1. From the Prismic dashboard, select the Wellcome Collection Project 

[[images/dashboard.gif]]

2. On the next screen click the 'New' button

[[images/new.gif]]

3. Search for and then click on 'Feature cohort'

[[images/search_cohort.gif]]

4. Enter a name and description for the cohort

[[images/cohort_fill.gif]]

5. Then click save, then publish and publish immediately

[[images/save.gif]]

[[images/publish.gif]]

[[images/publish_now.gif]]

### Feature Flags

Feature flags are used to determine whether a particular feature is enabled or disabled for a particular group, or carries a more specific value.

#### Creating feature flags

1. From the Prismic dashboard, select the Wellcome Collection Project 

[[images/dashboard.gif]]

2. On the next screen click the 'New' button

[[images/new.gif]]

3. Search for and then click on 'Feature flag'

[[images/search_flag.gif]]

4. Enter a name and description for the flag
5. Click link under 'cohort settings' to add a cohort and then choose whether the flag should be on or off
6. Additionally, you can add a text value for the flag in the flagValue field.
7. Click 'add a new element...' and repeat step 5, if you wish to add more cohorts

[[images/flag_fill.gif]]

8. Finally, click save, then publish and publish immediately

[[images/save.gif]]

[[images/publish.gif]]

[[images/publish_now.gif]]

## Using feature flags

It's best to wrap feature flags around the minimum amount of code required to hide the feature from the user.

### Use in modules
```JS
    import {isFlagEnabled, getFlagValue} from '../util/flag-status';
    const [flags] = ctx.intervalCache.get('flags');
    const flagEnabled = isFlagEnabled(ctx.featuresCohort, '<name_of_flag>', flags);
    const flagValue = getFlagValue(ctx.featuresCohort, '<name_of_flag>', flags);
    if (flagEnabled) {
            // do stuff
    };

    // make use of flagValue somehow
```

### Use in views
```Twig
    {% if featuresCohort | isFlagEnabled('testFlag', featureFlags) %}
        // do stuff
    {% endif %}

    {{ featuresCohort | getFlagValue('testFlag', featureFlags) }}
```

## Use in client side javascript
```JS
    import { featuresCohort, featureFlags } from './components/feature-flags';
    import { isFlagEnabled, getFlagValue } from './utils/flag-status';
    const flagEnabled = isFlagEnabled(featuresCohort, '<name_of_flag>', featureFlags);
    const flagValue = getFlagValue(featuresCohort, '<name_of_flag>', featureFlags);

    if(isFlagEnabled(featuresCohort, 'testFlag', featureFlags)) {
        // do stuff
    };

    // make use of flagValue somehow
```

If the cohort a user belongs to, isn't attached to the flag you are testing against, then it falls back to the 'default' cohort settings. If those settings also don't exist, then isFlagEnabled will return false.