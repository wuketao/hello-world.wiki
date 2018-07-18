# pointer which point to a array, like: unsigned int (*a)[4]
`int line_decode2(char const*buf, unsigned int (*a)[4])`

`{`

	int i;

	int ret = 0;

	char const *p = NULL;
	char pch[1600] = {0};

	if (buf == NULL)	
	{
		fprintf(stderr, "buf invalid\n");
		return -1;
	}

	p = buf+9;
	for (i = 0; i < 4; i++)
	{
		memcpy(pch + 9 * i, p + 8 * i, 8);
		if (i > 0)
			pch[9*i - 1] = ' ';
	}

	ret = sscanf(pch, "%x %x %x %x", *a, *a + 1, *a + 2, *a + 3);
	if (ret != 4)
	{
		fprintf(stderr, "line invalid: %s\n", buf);
		return -1;
	}


	for (i = 0; i < 4; i++)
		(*a)[i] = ntohl((*a)[i]);

	printf("%x %x %x %x\n", (*a)[0], (*a)[1], (*a)[2], (*a)[3]);

	return 0;
`}`

# array element is pointer, like: unsigned int *a[4]
`int line_decode(char const*buf, unsigned int *a[4])`

`{`

	int i;

	int ret = 0;

	char const *p = NULL;

	char pch[1600] = {0};

	if (buf == NULL)	
	{
		fprintf(stderr, "buf invalid\n");
		return -1;
	}

	p = buf+9;
	for (i = 0; i < 4; i++)
	{
		memcpy(pch + 9 * i, p + 8 * i, 8);
		if (i > 0)
			pch[9*i - 1] = ' ';
	}

	ret = sscanf(pch, "%x %x %x %x", a[0], a[1], a[2], a[3]);
	if (ret != 4)
	{
		fprintf(stderr, "line invalid: %s\n", buf);
		return -1;
	}


	for (i = 0; i < 4; i++)
		*a[i] = ntohl(*a[i]);

	//printf("%x %x %x %x\n", *a[0], *a[1], *a[2], *a[3]);

	return 0;
`}`

`void line_test(void)`

`{`

	char data[1024] = ":1048D0000A000000090000000A00000009000000B2";

	unsigned int ld[4] = {0};

    unsigned int *pld[4] = {0};

	unsigned int arr[4] = {0};
    
    unsigned int (*parr)[4] = NULL;

	int ld_len = sizeof(ld) / sizeof(unsigned int);

	int arr_len = sizeof(arr) / sizeof(unsigned int);

	int i;

    for (i = 0; i < 4; i++)
    {
        pld[i] = ld + i;
    }
    
	line_decode(data, pld);

	for (i = 0; i < ld_len; i++)
		printf("%d%s", ld[i], i == ld_len - 1 ? "\n" : ", ");

    parr = &arr;
	line_decode2(data, &arr);
	for (i = 0; i < arr_len; i++)
		printf("%d%s", arr[i], i == arr_len - 1 ? "\n" : ", ");
`}
`