## run rake from server
- ssh to remote machine or kubectl to remote plds
- execute "rails console"
```
require 'rake'
Rails.application.load_tasks
Rake::Task['my_task'].invoke

```