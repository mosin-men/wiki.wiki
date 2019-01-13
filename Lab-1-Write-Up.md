***
| **Due** Jan 25 by 1pm | **Points** 100 | **Submitting** a file upload | **File Types** rs | **Available** Jan 9 at 1:35pm - Jan 28 at 1pm |
***
## Overview
You will be testing your virtual machine, and you will be upgrading the tools on them.

The assignment will allow you to practice many of the language features regarding Rust. Also, you will be carrying this assignment to your actual operating system.

## Pre-Assignment
1. Run the virtual machine RVOS.vdi on VirtualBox.

2. Log in with user rvos and with password rvos.

3. If you have network access, you can update rust by typing: rustup update

You will be creating a Rust program in your group. This is to get you started with the syntax and semantics of the Rust programming language.

Start a new rust project by typing 'cargo new lab1'. This will create a new folder called lab1 and set up several files inside of this folder, including a local git repository.

The file you're looking to edit is src/main.rs. Do not change this name, otherwise Cargo won't be able to compile it for you. Furthermore, in your operating system, you will have multiple files. However, for this lab, do not split your code among multiple files. Instead, write all of the relevant code in main.rs.

## Assignment
You will be creating the "vector" class manually by using stack memory (arrays). It will be called StackVec. Since you're using an array as the storage for this vector, you must make sure that you use lifetimes and generics. You will be using this stack vector class in your operating system where you will not have the standard library. So, get used to programming in a more or less baremetal way.

```rust
struct StackVec<'a, T: 'a>
{
     buffer: &'a mut [T], //This a reference to the storage array.
     size: usize //This is total number of used elements in the vector.
}
```

Above, 'a is the lifetime of the array of T's, which is a generic type. A generic type is specified when the StackVec is declared in Rust. Therefore, the array you pass to the StackVec must have be in a scope at all times the StackVec is in scope.

All arrays have a .len() member function to determine its maximum size.
## Members Required
1. new(storage) -> StackVec<'a, T>. Returns a new vector that uses the given storage as storage.

2. size(self) -> usize. Returns the number of elements in the vector.

3. buffer_size(self) -> usize. Returns the maximum number of elements allowed in the vector.

4. push(mut self, data) -> Result<(), ()>. Pushes "data" onto the bottom of the vector and increases the number of elements in the vector by 1. Returns Ok if it can do this or Err if there isn't enough room.

5. pop(mut self) -> Result<&mut T, ()>. Pops the top of the vector and returns a reference to that element wrapped in Ok. If there are no elements to pop, this returns Err.

6. iter(self) -> StackVecIterator<T>. Returns the top of the vector as an iterator.

7. core::ops::Index<usize> and core::ops::IndexMut<usize> traits must be implemented to allow for an indexer, such as myinstance[0]. See: https://doc.rust-lang.org/core/ops/trait.Index.html and https://doc.rust-lang.org/std/ops/trait.IndexMut.html

## Iterator Structure
```rust
struct StackVecIterator<'a, T: 'a> {
     vector: &'a StackVec<'a, T>, //The vector to iterate across.
     location: usize, //The element the iterator is currently on.
}
```

The StackVecIterator struct is created through the StackVec.iter() member function. This allows your StackVec structure to be used in for loops, such as for i in myinstance.iter() { }.

You must implement the Iterator trait for the StackVecIterator structure. See: https://doc.rust-lang.org/core/iter/trait.Iterator.html

## Macros
You will be creating the stackvec![] macro, which functions exactly like vec![], except that it always takes at least one parameter: the storage array.

You will need to use macro_rules! to create this. You must have two arms: one with nothing but the storage and the other with a storage an a variable number of elements to push onto the vector. Make sure that there is enough storage for the vector to push all given elements. If not, panic and tell the user there were not enough elements to store. You can use the .expect() function of the Option structure that is returned by the push() member function.

To get you started, use:
```rust
macro_rules! stackvec {
     ($storage:expr) => (
       {
            let ret = StackVec::new($storage);
            ret
       }
     );
     //Place your storage and variable number of elements macro here:
     () => ();
}
```

Finally, build a command system to handle the interaction as shown below. You must support the commands: get, set, print, push, pop, and quit. Use a match statement to match these commands.

## Example Interaction
How to create the interaction:

1. Create an array of 5 f64s (double)

2. Use the array to create a new StackVec using the macro stackvec![]

3. get will get an element. If the element doesn't exist, output Invalid index #xxxx

4. set will set an element. If the value given is >= size, then output Invalid index #xxx

5. print will print all elements in the vector. Use your iterator and a for loop for this.

6. push will use the .push() member function to push the given element onto the vector. Use an if let expression to determine if the value was successfully pushed, or not. If not, output "Vector is full."

7. pop will use the .pop() member function to print. Use an if let expression to determine if .pop() is Ok or Err. If it is Err, output "Vector is empty."

8. quit will immediately break the loop and quit the program. Do not use process::exit. Instead, just break the loop and let main() complete.

```
~$ ./lab1
Enter a command ('quit' to quit): get 0
Invalid index #0 
Enter a command ('quit' to quit): set 0 10
Invalid index #0
Enter a command ('quit' to quit): print
Vector is empty.
Enter a command ('quit' to quit): push 10
Pushed back 10.0000
Enter a command ('quit' to quit): push 33.4
Pushed back 33.4000
Enter a command ('quit' to quit): get 0
Value at 0 = 10.0000
Enter a command ('quit' to quit): get 1
Value at 1 = 33.4000
Enter a command ('quit' to quit): print
[000] = 10.0000
[001] = 33.4000
Enter a command ('quit' to quit): get 0
Value at 0 = 10.0000
Enter a command ('quit' to quit): set 1 2.14
Value at 1 = 2.1400
Enter a command ('quit' to quit): print
[000] = 10.0000
[001] = 2.14000
Enter a command ('quit' to quit): pop
Popped 2.1400
Enter a command ('quit' to quit): pop
Popped 10.0000
Enter a command ('quit' to quit): pop
Vector is empty.
Enter a command ('quit' to quit): quit
```
## Hints
1. You can format output via print! and println! by using formats: https://doc.rust-lang.org/std/fmt/index.html .

2. There is no cin or cout for Rust. Instead, use print! and println! for cout and use stdin() from std::io::stdin to read lines and build strings from user input.

3. Rust doesn't have anything standard like sscanf. Instead, there is a crate called scan_fmt that provides the scan_fmt! macro to give you the same effect: https://docs.rs/scan_fmt/0.1.3/scan_fmt/ .
4. You need to add "extern crate scan_fmt;" as shown in the document to use it.

5. To use scan_fmt, add the scan_fmt line in your Cargo.toml file:
```
[dependencies]
scan_fmt = "0.1.3"
```
6. You may use eprint! and eprintln! to print to stderr. There is a race condition that will not flush when you print out the prompt. Unless you manually flush it, you're not guaranteed that your prompt will write before scanln_fmt! is executed.

7. NO unsafe contexts will be used.

## Compiling and Running
Use cargo to compile and run your program:
```
cargo build
```
and
```
cargo run
```
This command will bring up your command interface and start accepting user inputs as shown in the Example Interaction section.
## Submission
As a group, submit your Rust file (main.rs).