# Channels or Groups

## Introduction

Some limited channels functionality exists in Periscope since beginning but they started to play important role after implementation of private transmissions. They are called "Groups" in application, probably to distinguish them from the original channels but internally in API the name "channels" is still used in enpoint names and json results.

To access channels functionality REST API is used - different from the original API which is mostly json based. The results from calls are still in json but the arguments are sent in url and the authentication information is in request headers.

The REST API can be also used in "standard" calls, some of them, mainly public api, which doesn't need any authentication has only REST form. The example is:

`https://api.periscope.tv/api/v2/getUserPublic?user_id=[user_id]`

It is important to use proper method: GET, PUT, PATCH, DELETE with REST otherwise it will not work. On the other hand the "standard" API calls are using PUT method always because they send json arguments.

## The api server

It is not clear which api server url is the right one. Now the api responds on the:

`https://api.periscope.tv`

and 

`https://proxsee.pscp.tv` 

because the second one is currently defined and the API_HOST in sources the I'd recommend to use this one.

This documentation describe the services with the path and the name, without the server and protocol url part.  

## The process

The first thing to do is to get authorization token. All subsquent channel api calls require this token instead of the SID used in json API.
The token expires after some time, so every call the results have to be checked and in case of getting token expired error the api call to get new token must be done.


## Getting authorization token for service

`
    POST /api/v2/authorizeToken
`

The getAuthorizationTokenForService is actually the json API. The parameters are sent in body:

### Request parameters


    @Body
    AuthorizeTokenRequest 
    {
        String cookie,
        String service
    }


* cookie - the session id (SID)
* service - the name of service to get the token, to get the token for channels API must be "channels"

### Request response

    AuthorizeTokenResponse
    {
        String authorization_token    
    }

### Error responses

* 400 Bad Request `{"success":false,"msg":"Bad Request"}`
* 405 Method Not Allowed



## List of user channels

`GET /api/v2/channels`

The getChannels service respond with the list of all channels the authorized user belongs to (based on the authorization token)

### Request parameters

    @Header
    Authorization token

    @Query
        languages List<String>, 
        for_global boolean

* token - the auhorization token from getAuthorizationTokenForService 
* languages - the list of languages (not tested)
* for_global - ?
 

### Request response

    PsGetChannelsResponse
    {
        List<PsChannel> Channels
    }

This is the response definition from application sources, but the server respond with additional list of membership information (description to be done).

The channel information is:

    PsChannel
    {
        String CID,
        boolean RestrictMembersManagement,
        String Description,
        boolean Featured,
        long NMember,
        String Name,
        long NLive,
        String OwnerId,
        String PublicTag,
        String Slug,
        List<PsChannelThumbnail> ThumbnailURLs,
        int Type
    }

* CID - the channel id, the unique string identifying the channel
* RestrictMembersManagement - true if the owner make channel restricted (closed group)
* Description - should be description (to be checked - probably there is no value)
* Featured - ?
* NMember - number of members, but the counter is limited to 1000 even if the channel has more members
* Name - name of the channel (don't have to be uniqe)
* NLive - number of live streams (private broadcasts to the channel and shared public broadcasts)
* OwnerId - user id of channel creator
* PublicTag - ?
* Slug - ?
* ThumbnailURLs - list of urls with thumbnail pictures
* Type - ? (to be checked)

The PsChannelThumbnail class is defined as:

    PsChannelThumbnail
    {
        int height,
        String ssl_url,
        String url,
        int width
    }

* height - the height of the thumbnail in pixels
* width - the width of the thumbnail in pixels
* ssl_url - https url of the thumbnail
* url - http url of the thumbnail (to be checked)


### Error responses

* 400 Bad Request `{"success":false,"msg":"Bad Request"}`
* 405 Method Not Allowed

