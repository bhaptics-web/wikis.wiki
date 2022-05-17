### setup
- Ga Docs - https://firebase.google.com/docs/analytics/get-started?hl=en&platform=web
- ReactContext - https://reactjs.org/docs/context.html

### events
#### - automatically collected events - https://support.google.com/analytics/answer/9234069
|event|triggered when|parameters|
|-----|--------------|----------|
|click|when a user clicks a link that leads away from the current domain||
|file_download|when a user clicks a link leading to a file|file_extension, file_name, link_classes, link_domain, link_id, link_text, link_url|
|first_visit|the first name a user visits a website||
|page_view|each time the page loads or the browser history state is changed by the active site|page_location(page url), page_referer(previous page url), engagement_time_msec|
|scroll|the first time a user reaches the bottom of each page|engagement_time_msec|
|session_start|when a user engages the website||
|user_engagement|when the webpage is in focus for at least one second|engagement_time_msec|
|video_complete|when the video ends. For embedded YouTube videos that have JS API support enabled.|video_current_time, video_duration, video_percent, video_provider, video_title, video_url, visible (boolean)|
|video_progress|when the video progresses past 10%, 25%, 50%, and 75% duration time. For embedded YouTube videos that have JS API support enabled.|video_current_time, video_duration, video_percent, video_provider, video_title, video_url, visible (boolean)|
|video_start|when the video starts playing.|For embedded YouTube videos that have JS API support enabled.|video_current_time, video_duration, video_percent, video_provider, video_title, video_url, visible (boolean)|
|view_search_results|each time a user performs a site search, indicated by the presence of a URL query parameter|search_term, optionally ‘q_<additional key="">’ (where <additional key=""> matches an additional query parameter you specify to be collected under advanced settings)|
#### recommended events - https://support.google.com/analytics/answer/9267735?hl=en&ref_topic=9756175


### debug
- chrome extension - https://chrome.google.com/webstore/detail/google-analytics-debugger/jnkmfdileelhofjcijamephohjechhna
- firebase console - https://console.firebase.google.com/u/0/project/bhaptics-home-dev-b22d5/analytics/app/web:N2MxN2E0OWEtMWQ3YS00ZmI4LTgyOTAtZGQ1ZDIxOGMxOTcx/events/~2F%3Ft%3D1652751262385&fpn%3D134428313261&swu%3D1&sgu%3D1&sus%3Dupgraded&params%3D_r..layout.pageNumber%253D0%2526_u..pageSize%253D25&cs%3Dapp.m.events.overview&g%3D1
- firebase realtime - https://console.firebase.google.com/u/0/project/bhaptics-home-dev-b22d5/analytics/app/web:N2MxN2E0OWEtMWQ3YS00ZmI4LTgyOTAtZGQ1ZDIxOGMxOTcx/streamview/~2F%3Ft%3D1652763436642&fpn%3D134428313261&swu%3D1&sgu%3D1&sus%3Dupgraded&cs%3Dapp.m.streamview.overview&g%3D1

### Ref

- https://firebase.google.com/docs/analytics/get-started?hl=en&platform=web