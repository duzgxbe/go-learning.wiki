Welcome to the go-learning wiki!

```
a[ i[ b[ c[d][e] ].k[1][e][ c[d] ] ] ][d]
 
if is_in_index_map()
	...
	return

p1 = try_extract_index_params()

#1. p1 = i[ b[ c[d][e] ].k[1][e][ c[d] ] ] & d
a[p1[0]][p1[1]]


 loop p1
	 p1[0]:
	  	
	  	i[ b[ c[d][e] ].k[1][e][ c[d] ] ] 

	  	if is_in_index_map()
			...
			return

		p2 = try_extract_index_params()

	  	=/> #2. p2 = b[ c[d][e] ].k[1][e][ c[d] ]
	  	p1[0] = p2

	  		p2[0]:
				b[ c[d][e] ].k[1][e][ c[d] ]
				=/> #3. p3 = c[d][e] & e & c[d]

					p3[0]:
						c[d][e]
						=/> #4. p4 = d & e

							p4[0]:
								d =/> value

							p4[1]:
								e =/> value

					p3[1]:
						e =/> value

					p3[2]:
						c[d]
						=/> #5. p5 = d

							p5[0]:
								d =/> value


	 p1[1]:
	 	
	 	d =/> value
	 	p1[1] = value

```