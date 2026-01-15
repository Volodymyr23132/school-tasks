# school-tasks
// Remove something to make it work
fn main() {
    let x: i32 = 5;
    let mut y = 5;

    y = x;
   
    let z = 10; // Type of z^ i32 ?

    println!("Success!");
}


  
// Fill the blank
fn main() {
    let v: u16 = 38_u8 as u16;

    println!("Success!");
}




// Remove something to make it work
fn main() {
    let x: i32 = 5;
    let mut y = 5;

    y = x;
   
    let z = 10; // Type of z^ i32 ?

    println!("Success!");
}



// Fill the blanks to make it work
fn main() {
    assert_eq!(i8::MAX, 127); 
    assert_eq!(u8::MAX, 255); 

    println!("Success!");
}



// Fix errors and panics to make it work
fn main() {
    let v1 = 251_u8.wrapping_add(8);
    let v2 = u8::checked_add(251, 8).unwrap_or(0);

    println!("{},{}", v1, v2);
}



// Modify `assert!` to make it work
fn main() {
    let v = 1_024 + 0xff + 0o77 + 0b1111_1111;
    assert!(v == 1_597);

    println!("Success!");
}



// Fill the blank to make it work
fn main() {
    let x = 1_000.000_1; // f64
    let y: f32 = 0.12; // f32
    let z = 0.01_f64; // f64

    assert_eq!(type_of(&x), "f64".to_string());
    println!("Success!");
}

fn type_of<T>(_: &T) -> String {
    format!("{}", std::any::type_name::<T>())
}
