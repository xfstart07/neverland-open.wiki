@: Rails 配合 Whenever 定期执行任务
在网站中经常需要定时执行一些任务，例如：备份数据，统计数据，等。这时就会用到 Linux 中的一个命令 *cron*，用于设置周期性被执行的指令。而 *whenever* 是一个 Ruby Gem，用来方便写和部署 *cron* 命令的工具。

### Whenever

#### 安装 whenever，在 `Gemfile` 里面添加

'' gem 'whenever', :require => false

#### 使用
'' cd project-path
'' wheneverize .
将生成一个`config/schedule.rb`文件。

#### 例子
 
'' every 3.hours do
''   runner "MyModel.some_process"
''   rake "my:rake:task"
''   command "/usr/bin/my_great_command"
'' end
'' 
'' every 1.day, :at => '4:30 am' do
''   runner "MyModel.task_to_run_at_four_thirty_in_the_morning"
'' end
'' 
'' # run this task only on servers with the :app role in Capistrano
'' # see Capistrano roles section below
'' every :day, :at => '12:20am', :roles => [:app] do
''   rake "app_server:task"
'' end

#### 设置 Log 文件
在 `config/schedule.rb` 中添加
'' set :output, 'log/cron.log' # Log 路径

### 配合 Capistrano 做部署
在 `Capfile` 文件添加
'' require "whenever/capistrano"

在 `config/deploy.rb` 里添加
'' set :whenever_environment, defer { fetch(:stage) }
'' set :whenever_identifier, ->{ "#{fetch(:application)}_#{fetch(:stage)}" }

### Crontab 相关命令
查看列表
'' crontab -l

打印出来的信息如下：
'' # Begin Whenever generated tasks for: example_app
'' 0 1 * * * /bin/bash -l -c 'cd /path/example_app/releases/20160419090933 && RAILS_ENV=staging bundle exec rake products:list --silent >> log/cron.log 2>&1'
'' 
'' # End Whenever generated tasks for: example_app

删除所有任务
'' crontab -r

### 资源
[https://zh.wikipedia.org/wiki/Cron]
[https://github.com/javan/whenever]

