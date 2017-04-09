
# 1. Set up first.
config/environments/development.rb

```
config.action_mailer.delivery_method = :smtp
config.action_mailer.raise_delivery_errors = true
config.action_mailer.smtp_settings = {
  :enable_starttls_auto => true,
  :address => 'smtp.gmail.com',
  :port => '587',
  :domain => 'smtp.gmail.com',
  :authentication => 'plain',
  :user_name => 'user_name@gmail.com',
  :password => 'gmail_password'
}
```

# 2. Automatically generate mailer class.

command
```
rails generate mailer NoticeMailer sendmail_confirm
```

```
      create  app/mailers/notice_mailer.rb
      invoke  erb
      create    app/views/notice_mailer
      create    app/views/notice_mailer/sendmail_confirm.text.erb
      invoke  test_unit
      create    test/functional/notice_mailer_test.rb
```


# 3 You can check console.

```
$ rails c
NoticeMailer.sendmail_confirm.deliver
```

Confirm whether mail was sent. If it is strange, the setting is wrong, so check again.

# 4 Send from view 

```
  def mail_send
    @mail = NoticeMailer.sendmail_confirm.deliver
    render :text => 'send finish'
  end
```

```
<%= link_to 'Send Mail', action: "mail_send" %>
```
