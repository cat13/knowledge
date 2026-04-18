# recycleview

## good practice

do not add remove element from backed datasource. replacing entire datasource and re-render entire list view is better approach. which means re-assign datasource force to re-render.

if add/remove data from datasource is common and need animation around it. consider using listadapter instead of adapter in RecycleView.adapter

  

# Loading data

## using coroutines

- **coroutine scope.** suggest using **viewLifecycleOwner.lifecycleScope** because it will kill all coroutines of scope if the view destroyed.