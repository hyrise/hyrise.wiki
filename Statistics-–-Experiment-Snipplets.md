This python function simulates a __predicate__ between two columns. It is not cleaned up, but can be used to understand the behavior of predicate statistics by example.

```
import numpy as np
import random

def experiment(dc1, min1, max1, dc2, min2, max2, iterations=1000, rc=100, op=lambda x, y: x==y):
  rc_result_sum = 0
  common_min = max(min1, min2)
  common_max = min(max1, max2)
  common_values_dc1 = round(dc1*(common_max-common_min)/(max1-min1))
  common_values_dc2 = round(dc2*(common_max-common_min)/(max2-min2))
  
  # sorting by common_values_dc
  switched = common_values_dc1 > common_values_dc2
  ((common_values_dc1, dc1, min1, max1), (common_values_dc2, dc2, min2, max2)) = sorted([(common_values_dc1, dc1, min1, max1), (common_values_dc2, dc2, min2, max2)])
  
  # generating spaces (dc1_values_commons is a subspace of dc2_values_commons)
  dc2_values_commons = list(np.linspace(common_min, common_max, common_values_dc2))
  dc2_values_others = list(np.linspace(common_max+1, common_max+2, dc2-common_values_dc2))
  dc2_values = dc2_values_commons + dc2_values_others
  dc1_values_commons = random.sample(dc2_values_commons, common_values_dc1)
  dc1_values_others = list(np.linspace(common_min-2, common_min-1, dc1-common_values_dc1))
  dc1_values = dc1_values_others + dc1_values_commons
  
  # generate columns and simulate predicate
  for _ in range(iterations):
    col1 = [random.choice(dc1_values) for i in range(rc)]
    col2 = [random.choice(dc2_values) for i in range(rc)]
    rc_result_sum += sum([op(element2, element1) if switched else op(element1, element2) for element1, element2 in zip(col1,col2)])
  return rc_result_sum / iterations


experiment(dc1=10, min1=0, max1=10, dc2=20, min2=-10, max2=20)
experiment(dc1=10, min1=0, max1=10, dc2=20, min2=-10, max2=20, iterations=1000, rc=100, op=lambda x, y: x<y)

```

For __joins__ replacing the line `rc_result_sum += sum(…` with the following might work (untested):
```
rc_result_sum += sum([op(element2, element1) if switched else op(element1, element2) for element1 in col1 for element2 in col2])
```