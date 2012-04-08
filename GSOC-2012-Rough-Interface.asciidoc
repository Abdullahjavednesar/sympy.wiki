"""This is a tentative interface for the Group theory module which I plan to make as a part of GSOC 2012"""

I have made this interface for the abelian group of 'all positive integers less than 9 and relatively prime to 9'

>>>G.Group([1,2,4,5,7,8],'%9')
#here 1st parameter is the group and 2nd is the operation of the group
>>>G.is_abelian()
True

>>>G.identity()
1

>>>G.order_group()
6

>>>G.inverse(4)
7

>>>G.order_element(1)
1

>>>G.order_element(2)
6

>>>G.gens()     #generators of G
2

>>>H=[1,4,7]

>>>H.is_subgroup(G)
True

>>>H.is_normal(G)
True

>>>H.coset(8)
[8,5,2]


>>>











