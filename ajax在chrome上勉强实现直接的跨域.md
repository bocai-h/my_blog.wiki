````
   var settings = {
            "async": false,
            "crossDomain": true,//这一句就是关键的跨域
            "url": "http://aaa.bbb.cn/api/v1/wechat_auth/auth_owner",
            "method": "POST",
            "headers": getHeaders(),
            "dataType": 'json',
            "data": {
                      owner_name: owner_name,
                      contact_mobile:contact_name,
                     }
        }
        jQuery.ajax(settings).done(function(response) {
            //console.log(response)
            //var temp=JSON.parse(response);//
            if(response.status_code == "200") {
                var url_page = response.result.siginal
                var token = response.result.token
                if(url_page == "redirect_room_binding") {
                    openNewWindows("room_binding.html","room_binding");
                }else if(url_page == "redirect_owner_repair"){
                    openNewWindows("/app/Owner/userCreateRepairList.html?token="+token,"userCreateRepairList");
                }
            }else{
                console.log(response.errmsg)
            }
        });
````