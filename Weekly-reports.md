> From now on, weekly reports and other posts can be viewed [here](https://larsgw.blogspot.nl/search/label/Weekly%20Report) as well.

## Week 28

I made a test JavaScript file for NodeJS to practice it, and prepare more for the project. The result ([here](https://github.com/larsgw/contentmine-fellowship/blob/master/js/test.js)) is a small program with some options:

    Options:
    
      -h, --help     output usage information
      -V, --version  output the version number
      -o <path>      File to write data to
      -c <path>      File to print
      -t <string>    Text to print
      -d <string>    Data to write to file
      -v <string>    Verbosity: DEBUG, INFO, LOG, WARN or ERROR

I made a custom logger and a program to parse passed arguments. The option to parse with the commander module, as seen here:

    var program = require(commander);
    
    program.parse(process.argv);

which is used in the `quickscrape` code as well, didn't really work for me. Maybe I did something wrong.

When I run the following code

    var program = require('commander');
    
    program
      .option('-t',
	      'Test A')
      .option('-T',
	      'Test B')
     .parse(process.argv);

    console.log(program);

like this

    node file.js -t 'Test_A' -T 'Test_B'

the console outputs this:

    { commands: [],
      options: 
      [ { flags: '-t',
  	required: 0,
	optional: 0,
	bool: true,
	long: '-t',
	description: 'Test A' },
        { flags: '-T',
	  required: 0,
	  optional: 0,
	  bool: true,
	  long: '-T',
	  description: 'Test B' } ],
      _execs: {},
      _allowUnknownOption: false,
      _args: [],
      _name: 'file',
      Command: [Function: Command],
      Option: [Function: Option],
      _events: { '-t': [Function], '-T': [Function] },
      rawArgs: 
      [ 'node',
        '/home/larsw/public_html/cm-repo/js/file.js',
        '-t',
        'Test_A',
        '-T',
        'Test_B' ],
      T: true,
      args: [ 'Test_A', 'Test_B' ] }

This doesn't seem right to me. If is understand correctly, `'Test_A'` is passed to `-t` and `'Test_B'` to `-T`. Instead, `commander` seems to say `-t` and/or `-T` passed (`T: true` is present when you pass only `-t` too), and two strings are passed without context. Maybe there's something wrong with the `program.option()` things. Maybe my knowledge about command line arguments is incorrect, but I don't think to this extent. Just the same, I made a parser myself. Not sure if it follows any standard, but it works for me, for now. I will update the documentation shortly.

Next week I'll look into `norma` to see how it changes the format of papers from XML/HTML to sHTML, and ChemicalTagger to see how it recognises sentences.

## Week 27

I updated [Citation.js](https://larsgw.github.io/citation.js/) to accept `quickscrape`'s results.json. Results can be viewed [here](https://larsgw.github.io/citation.js/demo.html#cm-in).

I made a card prototype for the database HTML page, using data extracted with quickscrape. It's mainly, although not advanced, a design thing, but it's nice to see what information I can fit. Results are [here](https://larsgw.github.io/contentmine-fellowship/html/card.html).

I have taken a look at quickscrape. What I'd like to do is to practise building a similar program myself, first just outputting strings to the command line, later processing arguments, to eventually use in my project.

I'll probably try to do that next week.

## Week 26

Start of the project. What I am going to do:

* update [Citation.js](https://larsgw.github.io/citation.js/) to accept `quickscrape`'s results.json
* look into `quickscrape` and the other programs, mainly to see how I can make a similar command for my own project
* perhaps add/improve some scrapers
* try to make a card prototype for the database

No real work yet, but some orientation and preparing until I have some more information.