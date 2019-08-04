# Channels or Groups

## Introduction

Some limited channels functionality exists in Periscope since beginning but they started to play important role after implementation of private transmissions. They are called "Groups" in application, probably to distinguish them from the original channels but internally in API the name "channels" is still used in enpoint names and json results.

To access channels functionality REST API is used - different from the original API which is mostly json based. The results from calls are still in json but the arguments are sent in url and the authentication information is in cookies.

The REST API can be also used in "standard" calls, some of them, mainly public api, which doesn't need any authentication has only REST form. The example is:
`https://api.periscope.tv/api/v2/getUserPublic?user_id=[user_id]`

It is important to use proper method: GET, PUT, DELETE with REST otherwise it will not work. On the other hand the "standard" API calls are using PUT method always because they send json arguments.

## 