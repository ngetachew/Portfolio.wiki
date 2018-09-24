The first thing I did on Wednesday was fixing the sensor problem from last week. The use of the _thread module made this really simple. All I had to do was call the `start_new_thread()` function and pass in the names of the two functions like so:

`_thread.start_new_thread(self.step,())`
 
`_thread.start_new_thread(self.stopAtTop,())`

where `step()` is a function that uses the stepper module's `relativeMove()` function as long as a global variable reads true, and `stopAtTop()` continually updates that global variable. Conveniently, the `_thread` module kills the threads when the functions return.

After this, the Perpetual Motion Machine was functioning