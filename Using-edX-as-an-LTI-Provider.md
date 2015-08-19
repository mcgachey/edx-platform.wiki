The following are some quick-and-dirty instructions for getting the edX LTI provider up and running and displaying content in Canvas. This document will be superseded by the official edX LTI provider documentation.

The LTI provider functionality is encapsulated in the lti_provider app (edx-platform/lms/djangoapps/lti_provider). The feature is disabled by default; in order to enable the functionality there are three things that have to be set:
* FEATURES['ENABLE_LTI_PROVIDER'] = True
* INSTALLED_APPS += ('lti_provider',)
* AUTHENTICATION_BACKENDS += ('lti_provider.users.LtiBackend',)
The first turns on the LTI provider feature flag, the second adds the lti_provider Django app to the edX platform, and the third enables the LTI backend to authenticate users to the system. Note that this authentication backend is specialized only to launch content over LTI; there is a different project currently in flight to allow SSO using LTI (see https://github.com/edx/edx-platform/pull/8930).