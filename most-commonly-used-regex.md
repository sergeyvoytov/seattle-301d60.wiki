# Commonly used regex
## Valid email 
Matches any valid email inside text

\b[\w.!#$%&’*+\/=?^`{|}~-]+@[\w-]+(?:\.[\w-]+)*\b

## Username (simple) 
Minimum length of 3, maximum length of 16, composed by letters, numbers or dashes.
/^[a-z0-9_-]{3,16}$/

## Strong password 
Minimum length of 6, at least one uppercase letter, at least one lowercase letter, at least one number, at least one special character
(?=^.{6,}$)((?=.*\w)(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9])(?=.*[|!"$%&\/\(\)\?\^\'\\\+\-\*]))^.*