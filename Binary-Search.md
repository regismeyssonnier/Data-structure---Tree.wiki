# Binary Search

## 1. Find the number

This binary search find the number NB in the fastest way. The method **`ll binary_searchGBS(ll &nb)`** do this task.

## 2. Procedure ll binary_searchGBS(ll &nb) 

This procedure made a binary search in reducing the interval between the **low** and **high** variable.

```c++
    ll binary_searchGBS(ll &nb) {

	ll ans = 0;

	ll low = 0, high = numeric_limits<ll>::max(), mid = 0;

	while (low <= high) {

		mid = (low + high) / 2;
		if (determine(mid)) {
			low = mid + 1;
			ans = low;
		}
		else {
			high = mid - 1;
		}
		nb++;
	}

	return ans;
    }
```


