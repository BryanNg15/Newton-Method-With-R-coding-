# Newton-Method-With-R-coding-
initial number=n #change for your guess
f=function(n){
 # the function let said x^2-2
}
fprime=D(#the function,"n")
next_iteration=initial number-f/fprime
if (next_iteration=initial number) {
    print("answer converged to:", next iteration)
    }
    
The below one will be the suggested code by copilot
# Define the function and its derivative
f <- function(n) {
  return(n^2 - 2)  # Example function: f(x) = x^2 - 2
}

# Derivative of the function
fprime <- function(n) {
  return(2 * n)  # Derivative: f'(x) = 2x
}

# Initialize starting point (guess)
initial_number <- 1.5  # Initial guess (you can change this)

# Newton's method iteration
next_iteration <- initial_number - f(initial_number) / fprime(initial_number)

# Loop until convergence
tolerance <- 1e-6  # Tolerance level to check convergence

# Iterate until the change is smaller than tolerance
while (abs(next_iteration - initial_number) > tolerance) {
  initial_number <- next_iteration
  next_iteration <- initial_number - f(initial_number) / fprime(initial_number)
}

# Print the result
cat("Answer converged to:", next_iteration, "\n")
