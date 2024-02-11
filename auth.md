## NoMethodError: undefined method `downcase' for nil:NilClass  
https://github.com/lynndylanhurley/devise_token_auth/issues/1540

## ActionDispatch::Request::Session::DisabledSessionError  
https://blog.furu07yu.com/entry/rails7-devise-token-auth#ActionDispatchRequestSessionDisabledSessionError%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6   

https://github.com/heartcombo/devise/issues/5443

## devise_token_auth setting  
The token will be changed in each request by default.  
So I had to modify it like this.  
`config.change_headers_on_each_request = false`  
https://serip39.hatenablog.com/entry/2022/04/24/200000

## authentication with email
In the app/models/user.rb file, we should add :confirmable.  
https://qiita.com/mtoyopet/items/076b623ac72f4f83c5f6#confirmable%E3%82%92%E6%9C%89%E5%8A%B9%E3%81%AB%E3%81%99%E3%82%8B