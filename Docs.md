<h1>
The Computing Machine Documentation
</h1>
Your personal computer on Discord

## About
The Computing Machine is a simple Discord Bot that aims to carry out simple computational tasks in Discord hence increasing productivity in the Discord environment.
It is aimed at technology and engineering based communities/servers. It consists of commands that are useful and that people would actually use. It is written using the <a href="https://pycord.dev ">py-cord</a> library. Some of its functions use Pythonic syntax to accept input, though no Python knowledge is required to operate the bot. The docs will hopefully clear any doubts that the user has.

## Command division
The bot is divided into 5 sub-commands, namely:
- `calculus`
- `maths`
- `utility`
- `processing`
- `generation`

### Calculus
The calculus sub-command has 3 slash commands under it.
TCM uses the [sympy](https://www.sympy.org/en/index.html) library for calculus computation, the following functions support trigonometric functions as well. 
All trig functions are the same except `cosec` which must be specified as `csc`

- `/calculus differentiation` - It takes in 2 inputs, the first one being the function you want to find the derivative of and the second is with respect to what variable do you want to differentiate. **Supported variables are: x,y,z,a,b,c,s,p,q,r [both in small and caps].** 
- `/calculus integrate` - It takes in 2 inputs as well., the first one is the function you want to find the integral of and the second one is the the variable with respect to which you'll integrate. This is, quite obviously, indefinite integration.
- `/calculus integrate_finite` - It takes in 4 arguments, the function, the `wrt(with respect to)` variable and the limits, the variables `lim1` and `lim2` being limits one and two respectively.

### Maths
The math function utilizes a bunch of Python packages and libraries, a few of them are [numpy](https://numpy.org/), [mathparse](https://github.com/gunthercox/mathparse), [hashlib](https://docs.python.org/3/library/hashlib.html), [matplotlib](https://matplotlib.org/).

- `/maths evaluate` - It takes in a simple arithmetic expression for an input, you can use the usual notation like `(2 + 5) * 6` for example. *Remember to leave a single space gap after each element of the expression.* It does **not** use the `eval` function, it instead uses a parser. \
**BETA: You can enter nlp input into this parser as well, though this is still in a testing phase. e.g. `five plus four` or `seventeen times four`. Read the mathparser package docs to know more**
- `/maths graph` - It takes in a function with x,y variables as an input. It uses matplotlib to plot the graph. Since the library uses `numpy` to evaluate the function, functions like `log`, and other trigonometric functions won't work as usual. You need to mention the numpy equivalent of such functions:
`np.log(x)`, `np.sin(x)` [reference](https://numpy.org/doc/stable/reference/routines.math.html), etc. The functions must be in the variable `x`.
- `/maths average` - Takes in input a set of integers seprated by a single space and returns the set's average. e.g. ` 1 2 3 ` output: `2.0` 
- `/maths quadratic` - Solves quadratic equations by taking `a`,`b`,`c` variables as the input.
- `/maths hash` - Hashes a given string using the following  algorithms: `md5`, `sha1`, `sha256`, `sha512`. It takes in two inputs, the algorithm and the string itself to hash. Refer to the hashlib library docs to know more about hash algorithms.

### Utility
The utility functions refer to general utilities like conversion of units, conversion of integers from decimal to binary, i.e. changing of bases etc.

- `/utility convert` - As the name suggests it converts values from one unit to another. Supported units are as follows: `m`,
`cm`,
`mm`,
`km`,
`inch`,
`ft`,
`yd`,
`mile`,
`kg`,
`g`,
`mg`,
`lb`,
`oz`,
`celsius`,
`fahrenheit`,
`kelvin` 
It takes in 3 input, the value, the unit from which you are converting and the unit to which you're converting.

- `/utility decimal_to_binary`: This function takes a decimal number as input and converts it to its binary representation. It returns an embed message displaying the decimal number and its corresponding binary representation.

- `/utility decimal_to_hexadecimal`: This function takes a decimal number as input and converts it to its hexadecimal representation. It returns an embed message displaying the decimal number and its corresponding hexadecimal representation.

- `/utility decimal_to_octal`: This function takes a decimal number as input and converts it to its octal representation. It returns an embed message displaying the decimal number and its corresponding octal representation.

- `/utility binary_to_decimal`: This function takes a binary number as input and converts it to its decimal representation. It returns an embed message displaying the binary number and its corresponding decimal representation.

- `/utility hexadecimal_to_decimal`: This function takes a hexadecimal number as input and converts it to its decimal representation. It returns an embed message displaying the hexadecimal number and its corresponding decimal representation.

- `/utility octal_to_decimal`: This function takes an octal number as input and converts it to its decimal representation. It returns an embed message displaying the octal number and its corresponding decimal representation.

- `/utility generate_qrcode` - Takes in single variable named `data`, encode a URL, text, numbers any ASCII data you want.

- `/utility ping` - Pings the web server to know usage statistics and ping.

### Processing
A sub-command for processing functions like ocr and code execution

- `/processing ocr` - Takes in the URL of the image and outputs the text in the image, currently only supports text and not mathematical notations like square roots, etc.

- `/processing code_exec` - Uses the `pyston` API wrapper, learn more about it [here](https://github.com/shhivv/pyston). Takes in 2 arguments, one is the language in which you want to code in, the second is the code which you want to execute, no need to import headers libraries like stdio.h in C/C++.
Multi-line support is yet to be added for indentation sensitive languages like Python.

- `/processing screenshot` - Uses the [pyppeteer](https://pypi.org/project/pyppeteer/) library for screenshot website, takes a `https://` URL as input.

### Generation
A sub-command for generative models. I used an API for gpt-j 6B and code_gen 6B for code generation. It is also a paid API limited to 200 tokens per request. If you wish to see more of generative AI, please do consider supporting the Bot's Patreon!

- `/generation complete` - Completes any given text using gpt-j 6B model. I'm not responsible for what this model generates as it is not fin-tuned to produce `sfw` content.

- `/generation code_gen` - Generate code from some existing code, mostly trained on Python.

## Support
If you liked the bot and its functionalities, please do consider subscribing to the TCM Patreon: 
For tech-support open an issue in this repo or join the support server: https://discord.gg/7buxasBDvc
