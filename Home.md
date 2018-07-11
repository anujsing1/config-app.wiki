1) Bubble Sort

do 
  swap = false
  for index-> 0 to index < n-1
  if arr[index] > arr[index+1]
    swap( arr[index], arr[index+1])
    swap=true;
while(swap)

worst case complexity O(n2)


2) selection sort
for index -> 0 to index < n-1
   temp <- i
   for indexj -> index+1  to indexj < n
      if(arr[temp] < arr[indexj])
         temp = indexj;
   end for
   swap(arr[index], arr[temp])
end for

3) 

for reference https://visualgo.net/en/sorting 