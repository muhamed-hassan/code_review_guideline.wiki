![batman___protector_of_gotham_on_a_stormy_night_by_skyedigitaltales_di7q9ay-fullview](https://github.com/user-attachments/assets/c57f0f89-0e5a-4a50-97cf-defd830cbb6e)

You have to [validate](https://en.wikipedia.org/wiki/Software_testing) the `feature-branch` correctness ✅ as a black box, using the ticket as a reference before submitting the pull request:

* You shall have the expectation of what this piece of shall process which can be found in the ticket

* You SHOULD test this finished piece of code as a black of box using 2 paths of scenarios:
  - Happy scenario:
    - Which means testing the finished piece of code as a black of box using **valid inputs ✅**, then you have the check if the finished piece of code can **process them properly or not** by checking **the real outputs and comparing them with the expectations**.
  - Unhappy scenario:
    - Which means testing the finished piece of code as a black of box using **invalid inputs ❌**, then you have the check if the finished piece of code can **process them properly or not** by checking **the real outputs and comparing them with the expectations**.

***
***

# Example on a written program using C++:

```
    /*
    Problem definition:
    *******************
    Write a program that asks the user to enter the radius of a circle and then, computes and displays the circle's area and circumference
    */
```

## Normal scenario:

```
void executeNormalScenario() {
    
    // Inputs => assume it has been entered via the user
    // Note that its expected that radius should a positive value
    float radius = 5.5;

    // Processing
    float bi = 3.14159;
    float area = bi * radius * radius; // the correct mathematical formula of calculating the area of a circle
    float circumference = 2 * bi * radius; // the correct mathematical formula of calculating the circumference of a circle 

    // Outputs
    cout << "area = " << area << endl;
    cout << "circumference = " << circumference << endl;
}
```

## Happy scenario ✅:

```
void executeHappyScenario() {
    
    // Inputs => assume it has been entered via the user
    // Note that its expected that radius should a positive value
    float radius = 10.45; ✅

    // Processing
    float bi = 3.14159; ✅
    float area = bi * radius * radius; ✅ // the correct mathematical formula of calculating the area of a circle
    float circumference = 2 * bi * radius; ✅ // the correct mathematical formula of calculating the circumference of a circle 

    // Outputs
    cout << "area = " << area << endl;
    cout << "circumference = " << circumference << endl;
}
```

## Unhappy scenario 1 ❌:

```
void executeUnhappyScenario1() {
    
    // Inputs => assume it has been entered via the user
    // Note that its expected that radius should a positive value
    float radius = -8.64; // entering invalid input that represents a negative value ❌ which shall results a wrong output ❌

    // Processing
    float bi = 3.14159;
    float area = bi * radius * radius; // the correct mathematical formula of calculating the area of a circle
    float circumference = 2 * bi * radius; // the correct mathematical formula of calculating the circumference of a circle 

    // Outputs
    cout << "area = " << area << endl;
    cout << "circumference = " << circumference << endl;
}
```

## Unhappy scenario 2 ❌:

```
void executeUnhappyScenario2() {
    
    // Inputs => assume it has been entered via the user
    // Note that its expected that radius should a positive value
    float radius = 8.64;

    // Processing
    float bi = 5.77; // entering a wrong value of the BI constant ❌ that will result in a wrong output ❌
    float area = bi * radius * radius; // the correct mathematical formula of calculating the area of a circle
    float circumference = 2 * bi * radius; // the correct mathematical formula of calculating the circumference of a circle 

    // Outputs
    cout << "area = " << area << endl;
    cout << "circumference = " << circumference << endl;
}
```

## Unhappy scenario 3 ❌:

```
void executeUnhappyScenario3() {
    
    // Inputs => assume it has been entered via the user
    // Note that its expected that radius should a positive value
    float radius = 8.64; 

    // Processing
    float bi = 3.14159;
    float area = bi * radius - radius; // writing incorrect mathematical formula ❌ of calculating the area of a circle will result in a wrong output
    float circumference = 2 * bi * radius; // the correct mathematical formula of calculating the circumference of a circle 

    // Outputs
    cout << "area = " << area << endl;
    cout << "circumference = " << circumference << endl;
}
```

## Unhappy scenario 4 ❌:

```
void executeUnhappyScenario4() {
    
    // Inputs => assume it has been entered via the user
    // Note that its expected that radius should a positive value
    float radius = 8.64; 

    // Processing
    float bi = 3.14159;
    float area = bi * radius * radius; // the correct mathematical formula of calculating the area of a circle
    float circumference = 2 * bi + radius; // writing incorrect mathematical formula ❌ of calculating the circumference of a circle 

    // Outputs
    cout << "area = " << area << endl;
    cout << "circumference = " << circumference << endl;
}
```