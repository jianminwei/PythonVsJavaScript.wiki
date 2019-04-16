### Define short (nick) names for lengthy common functions

      const log = (x) => console.log(x)
      
      const E = React.createElement
      const R = ReactDOM.render
      const ID = (x) => document.getElementById(x)

      R( E('h1', null, 'Hi Jianmin'), ID('content'))

### Block scope

      function f1() {
          log('inside f1');

          function f2() {
              log('function f2() inside f1');
          }

          f2();
      }
      
      
      f1()
      VM210:1 inside f1
      VM210:1 function f2() inside f1
      
      f2()
      VM535:1 Uncaught ReferenceError: f2 is not defined
          at <anonymous>:1:1

### Function Default Parameters

	let today = new Date();
	undefined
	function makeDate(day, month = today.getMonth(), year = today.getFullYear()) {
		return new Date(year, month, day).toDateString();
	}

	makeDate()
	"Invalid Date"

	makeDate(16)
	"Tue Apr 16 2019"

	makeDate(16,7)
	"Fri Aug 16 2019"

	makeDate(16,7,1999)
	"Mon Aug 16 1999"

