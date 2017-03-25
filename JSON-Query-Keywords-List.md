# Custom JSON Keywords
##Received JSON
* `acc_type` : Account Type of user, one among `student`, `prof` or `admin`.
* `username` : Username of current user
* `password` : Password of current user
* `failed`   : To check login status, either 'True' or 'False`
* `logout`   : Whether user logged out or not
* `app_list` : The list of installed apps
* `error`    : A boolean as to whether there is an error or not
* `error_message` : Error messages , from `no_request`, `faulty_request`, `invalid_user`, `no_remove_parameter`
* `page_url` : The URL of the page to be installed
* `tile_url` : The URl of the tile image
* `dashboard_request` : A variable which is `True` if the dashboard is initialising a tile, otherwise `False`
* `dashboatrd_url` : The URL of the dashboard
* `is_interactive_tile` : To check whether tile is interactive or not , either `True` or `False`
* `load_current_page` : If `False` then load current page
* `fullscreen_on_click` : If `False` then turn off full screen capability , `True` by default
 
