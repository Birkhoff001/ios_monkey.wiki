ios monkey test的安裝及使用：
一.安裝
必要依赖安装：
# brew install libimobiledevice
# brew install imagemagick
# brew install -HEAD ideviceinstaller
安装release版：
# gem install smart_monkey  //终端模式直接smart_monkey
（这个step failed。解决方案：sudo gem install smart_monkey）
# (sudo) smart_monkey -a com.uqee.LyingDragonUnlock
（执行这一步报错：/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/2.0.0/universal-darwin14/rbconfig.rb:213: warning: Insecure world writable dir /usr/local/bin in PATH, mode 040777
INSTRUMENTS_TRACE_PATH : /private/var/root/Library/Logs/*.trace
RESULT_BASE_PATH : /private/var/root/Library/Logs/smart_monkey_result
{:app_path=>"com.uqee.LyingDragonUnlock", :run_count=>1, :time_limit_sec=>nil, :detail_event_count=>50}
=================================== Start Test (1/1) =======================================
cp: /var/root/Library/Logs/DiagnosticReports/*: No such file or directory
Attempting iOS Simulator system log capture via tail system.log.
Stop iOS system log capture.
/Library/Ruby/Gems/2.0.0/gems/smart_monkey-0.4.2/lib/smart_monkey/monkey_runner.rb:202:in `device': undefined method `strip' for nil:NilClass (NoMethodError)
	from /Library/Ruby/Gems/2.0.0/gems/smart_monkey-0.4.2/lib/smart_monkey/monkey_runner.rb:87:in `block in run_a_case'
	from /Library/Ruby/Gems/2.0.0/gems/smart_monkey-0.4.2/lib/smart_monkey/monkey_runner.rb:600:in `watch_syslog'
	from /Library/Ruby/Gems/2.0.0/gems/smart_monkey-0.4.2/lib/smart_monkey/monkey_runner.rb:82:in `run_a_case'
	from /Library/Ruby/Gems/2.0.0/gems/smart_monkey-0.4.2/lib/smart_monkey/monkey_runner.rb:49:in `block in run'
	from /Library/Ruby/Gems/2.0.0/gems/smart_monkey-0.4.2/lib/smart_monkey/monkey_runner.rb:46:in `times'
	from /Library/Ruby/Gems/2.0.0/gems/smart_monkey-0.4.2/lib/smart_monkey/monkey_runner.rb:46:in `run'
	from /Library/Ruby/Gems/2.0.0/gems/smart_monkey-0.4.2/bin/smart_monkey:58:in `<top (required)>'
	from /usr/bin/smart_monkey:23:in `load'
	from /usr/bin/smart_monkey:23:in `<main>'
还没解决。。。T.T）
