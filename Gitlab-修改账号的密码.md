## Gitlab 修改账号的密码

> 有时候我们可能忘记了账号的密码，邮箱还不能接受邮件信息，在能够使用`root`账号登陆到gitlab服务器的情况下，可以通过如下的操作从新设置密码。

#### 1、登陆到gitlab服务器，并执行如下命令`gitlab-rails console production`进去到控制台

示例：

```
sh-4.2$ gitlab-rails console production
/opt/gitlab/embedded/service/gem/ruby/2.1.0/gems/rouge-1.9.1/lib/rouge/lexers/shell.rb:20: warning: already initialized constant Rouge::Lexers::Shell::KEYWORDS
/opt/gitlab/embedded/service/gem/ruby/2.1.0/gems/rouge-1.9.1/lib/rouge/lexers/shell.rb:20: warning: previous definition of KEYWORDS was here
/opt/gitlab/embedded/service/gem/ruby/2.1.0/gems/rouge-1.9.1/lib/rouge/lexers/shell.rb:25: warning: already initialized constant Rouge::Lexers::Shell::BUILTINS
/opt/gitlab/embedded/service/gem/ruby/2.1.0/gems/rouge-1.9.1/lib/rouge/lexers/shell.rb:25: warning: previous definition of BUILTINS was here
Loading production environment (Rails 4.1.11)
irb(main):001:0>
```

#### 2、查询用户信息

- a、可以通过使用id进行查询，一般情况下超级管理员用户默认都是1。示例：`user = User.where(id:1).first`
- b、如果知道用户名，邮箱等，可以使用关键字`email`、`name`进行指定查询操作。示例：`user = User.where(email:'admin@example.cn').first`、`user = User.where(name:'admin').first`
- c、如果不知道以上信息，可以通过查询`admin:'true'`查询管理员信息。示例：`user = User.where(admin:'true').first`

示例：

```
irb(main):037:0> user = User.where(admin:'true').first
=> #<User id: 0, email: "admin@example.cn", encrypted_password: "$2a$10$a/jQ/hKKGDZssQZcoAcVHuA1bvQj2CYG40M1WJv2g2z...", reset_password_token: nil, reset_password_sent_at: nil, remember_created_at: nil, sign_in_count: 13, current_sign_in_at: "2018-01-23 05:16:40", last_sign_in_at: "2018-01-04 09:09:04", current_sign_in_ip: "127.0.0.1", last_sign_in_ip: "127.0.0.1", created_at: "2016-09-21 03:35:32", updated_at: "2018-01-23 05:16:40", name: "admin", admin: true, projects_limit: 10, skype: "", linkedin: "", twitter: "", authentication_token: "RepVMRbss5eF--19m8gq", theme_id: 2, bio: nil, failed_attempts: 0, locked_at: nil, username: "songxiongliang", can_create_group: true, can_create_team: false, state: "active", color_scheme_id: 1, notification_level: 1, password_expires_at: nil, created_by_id: nil, last_credential_check_at: nil, avatar: nil, confirmation_token: nil, confirmed_at: "2016-09-21 03:37:54", confirmation_sent_at: "2016-09-21 03:35:32", unconfirmed_email: nil, hide_no_ssh_key: false, website_url: "", github_access_token: nil, gitlab_access_token: nil, notification_email: "songxiongliang@360.cn", hide_no_password: false, password_automatically_set: false, bitbucket_access_token: nil, bitbucket_access_token_secret: nil, location: nil, encrypted_otp_secret: nil, encrypted_otp_secret_iv: nil, encrypted_otp_secret_salt: nil, otp_required_for_login: false, otp_backup_codes: nil, public_email: "", dashboard: 0, project_view: 0>
irb(main):038:0>
```

#### 3、修改密码，密码长度为至少8字符
- a、设置密码 `user.password` 
- b、密码校验 `user.password_confirmation` 
- c、保存密码修改 `user.save!` 

示例：

```
irb(main):032:0> user.password = '12345678'
=> "12345678"
irb(main):033:0> user.password_confirmation = '12345678'
=> "12345678"
irb(main):034:0> user.save!
=> true
```

> 设置完成可以使用新密码进行登陆