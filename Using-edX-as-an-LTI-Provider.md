The following are some quick-and-dirty instructions for getting the edX LTI provider up and running and displaying content in Canvas. This document will be superseded by the official edX LTI provider documentation.

For this feature, we assume that an edX course is created specifically to access over LTI (i.e. regular edX students cannot take the course). We implement this by cloning (exporting and importing) a course, and setting its completion date in the past. In our deployment we do not run any regular edX courses, using the Open edX installation purely for LTI courses. This is not a requirement, although it simplifies the user experience (see User Management below).

## Setting up edX
The LTI provider functionality is encapsulated in the lti_provider app (edx-platform/lms/djangoapps/lti_provider). The feature is disabled by default; in order to enable the functionality the ENABLE_LTI_PROVIDER feature flag must be set. This does three things:
* It enables the LTI provider functionality throughout the platform.
* It adds the lti_provider Django app to the edX context
* It enables the LTI backend to authenticate users to the system. 

Note that this authentication backend is specialized only to launch content over LTI; there is a different project currently in flight to allow SSO using LTI (see https://github.com/edx/edx-platform/pull/8930).

Once the platform is initialized with these three settings enabled, there will be four new database tables:
* lti_provider_gradedassignment
* lti_provider_lticonsumer
* lti_provider_ltiuser
* lti_provider_outcomeservice

If these tables are not present, check that the migrations have run properly.

## Setting up Canvas
Configuration on the Canvas side comes in two parts: installing the edX app, and adding content as assignments or module items.

### Installing the App
Before using the LTI Provider, you must first set up an OAuth key/secret pair for the LTI Consumer (Canvas in this case). The key and secret must be unique to the specific Canvas installation (or account on Instructure's hosted Canvas instance). It is recommended that keys be generated at a finer grain than that, in case you ever need to revoke access to the platform. We use a unique key/secret pair for every Canvas course that embeds edX content.

Generate a secure key and secret pair and add it to the edX platform, either using the Django admin console or by inserting directly into the lti_provider_lticonsumer table in the database. The consumer_name field is a convenience to simplify key management, and the instance_guid field should be left NULL (it will be filled in when an LTI request is made).

Once the consumer credentials have been added to the database, you can create the edX app in Canvas (in a course, use Settings->Apps->View App Configurations->Add App. Fill in the fields as follows:

* Configuration Type: Manual Entry
* Name: Some user-friendly name (we use "Open edX at Harvard")
* Consumer Key: The key that you generated in the previous step.
* Consumer Secret: The secret that you generated in the previous step.
* Launch URL: Leave blank.
* Domain: The domain of your Open edX server without any https. (e.g. openedx.example.com)
* Custom Fields: Leave blank.
* Description: Some user-friendly description.

### Content Addressing
The LTI provider can serve up any piece of courseware in a course (apart from those that have not yet been published). Content can be addressed at the section, the vertial or the component level (anything that is addressed by a usage ID). The content is determined by the URL to which the LTI launch request is sent, using the format:

https://openedx.example.com/lti_provider/courses/{course id}/{usage id}

The format of the course ID and the usage ID will vary depending on whether your edX installation uses split or regular Mongo. In the basic case (used by the devstack or the Full Stack installations), and example would be:
> {course id}: edX/DemoX/Demo_Course

> {usage id}: i4x:;_;_edX;_DemoX;_sequential;_basic_questions

> LTI URL: http://openedx.example.com/lti_provider/courses/edX/DemoX/Demo_Course/i4x:;_;_edX;_DemoX;_sequential;_basic_questions

Using split mongo, the same content would be addressed as:

> {course id}: course-v1:edX+DemoX+Demo_Course

> {usage id}: block-v1:edX+DemoX+Demo_Course+type@sequential+block@basic_questions

> LTI URL: http://openedx.example.com/lti_provider/courses/course-v1:edX+DemoX+Demo_Course/block-v1:edX+DemoX+Demo_Course+type@sequential+block@basic_questions

There isn't currently a great way to get these values for a given piece of content. The course id can be found in the URL when viewing a course in the LMS, and the usage ID can be found from viewing the page source for a piece of courseware (look for the data-usage-id attribute when inspecting an element). 

At Harvard we add content to Canvas using a custom tool that we have built (https://github.com/penzance/edx-in-canvas) that takes care of the course and usage id parsing. The tool is open source but alpha quality.

### Grading
By creating a module item with the above URL structure, you can load edX content in Canvas. To integrate the edX LTI provider also integrates with the Canvas grade book, there are two requirements:
* The LTI launch must be made from the Assignments section in Canvas (or from a module item that points to an assignment).
* The edX content must be a single component (i.e. a single problem, question, etc. Anything that has a 'Check' button).

There is currently a pull request in flight that will relax the second requirement (https://github.com/edx/edx-platform/pull/9023).

Assuming that these conditions are met, when a problem is launched by a student (note that somebody with the teacher role in Canvas cannot launch a graded assignment) its outcome will be returned to Canvas and stored in the gradebook.

## User Management
The Open edX LTI Provider is designed to make user management transparent to the end user. When a user first makes an LTI launch request, edX creates a new user account with a random username and password for that LTI identity. On subsequent LTI launches, edX will associate the LTI user with the existing edX account, and log that user in. It is not expected that users will ever have to visit the edX server itself, since all interactions will be mediated over LTI. In the case of an Open edX server that handles both LTI and regular edX content this may not be true, and users may find themselves logged in with a meaningless user name. If so they will have to log out and back in again with their edX identity.