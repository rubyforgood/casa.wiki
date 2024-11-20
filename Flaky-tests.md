## Failed to find volunteer when filtering  
First Seen: Nov 20, 2024
Last Seen: Nov 20, 2024
```
  1) casa_cases/index is filterable and linkable
     Failure/Error: raise ActionController::RoutingError, "No route matches [#{env['REQUEST_METHOD']}] #{env['PATH_INFO'].inspect}"

     ActionController::RoutingError:
       No route matches [GET] "/users/assets/images/favicon.svg"


     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/actionpack-7.2.1/lib/action_dispatch/middleware/debug_exceptions.rb:35:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/actionpack-7.2.1/lib/action_dispatch/middleware/show_exceptions.rb:32:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/lograge-0.14.0/lib/lograge/rails_ext/rack/logger.rb:18:in `call_app'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/railties-7.2.1/lib/rails/rack/logger.rb:29:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/actionpack-7.2.1/lib/action_dispatch/middleware/remote_ip.rb:96:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/request_store-1.7.0/lib/request_store/middleware.rb:19:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/actionpack-7.2.1/lib/action_dispatch/middleware/request_id.rb:33:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/rack-2.2.9/lib/rack/method_override.rb:24:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/rack-2.2.9/lib/rack/runtime.rb:22:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/actionpack-7.2.1/lib/action_dispatch/middleware/executor.rb:16:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/actionpack-7.2.1/lib/action_dispatch/middleware/static.rb:27:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/rack-2.2.9/lib/rack/sendfile.rb:110:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/rack-cors-2.0.1/lib/rack/cors.rb:102:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/railties-7.2.1/lib/rails/engine.rb:535:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/rack-2.2.9/lib/rack/urlmap.rb:74:in `block in call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/rack-2.2.9/lib/rack/urlmap.rb:58:in `each'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/rack-2.2.9/lib/rack/urlmap.rb:58:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/rack-2.2.9/lib/rack/builder.rb:244:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/capybara-3.40.0/lib/capybara/server/animation_disabler.rb:25:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/capybara-3.40.0/lib/capybara/server/middleware.rb:60:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/puma-6.4.2/lib/puma/configuration.rb:272:in `call'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/puma-6.4.2/lib/puma/request.rb:100:in `block in handle_request'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/puma-6.4.2/lib/puma/thread_pool.rb:378:in `with_force_shutdown'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/puma-6.4.2/lib/puma/request.rb:99:in `handle_request'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/puma-6.4.2/lib/puma/server.rb:4[64](https://github.com/rubyforgood/casa/actions/runs/11938626260/job/33277301154?pr=6103#step:9:65):in `process_client'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/puma-6.4.2/lib/puma/server.rb:245:in `block in run'
     # /home/runner/work/casa/casa/vendor/bundle/ruby/3.2.0/gems/puma-6.4.2/lib/puma/thread_pool.rb:155:in `block in spawn_thread'
     # 
     #   Showing full backtrace because every line was filtered out.
     #   See docs for RSpec::Configuration#backtrace_exclusion_patterns and
     #   RSpec::Configuration#backtrace_inclusion_patterns for more information.
     # ------------------
     # --- Caused by: ---
     # Capybara::ExpectationNotMet:
     #   expected to find link "Cool Volunteer" with href "/volunteers/925/edit" but there were no matches
     #   ./spec/system/casa_cases/index_spec.rb:20:in `block (2 levels) in <top (required)>'

Failed examples:

rspec ./spec/system/casa_cases/index_spec.rb:8 # casa_cases/index is filterable and linkable
```