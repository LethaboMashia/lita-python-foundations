## Section 1: Sign-up

function signUp(email, password):
  // Function wrapper — models real code structure

  IF email is empty OR missing "@" OR missing domain:
    STOP and return "Invalid email"
  // Validates format before hitting the database —
  // reject garbage early, save server resources

  IF password is shorter than 8 characters:
    STOP and return "Password too short"
  // Short passwords are brute-forced in seconds

  IF password has no uppercase letter:
    STOP and return "Must include uppercase"
  // Mixed case multiplies the character space
  // attackers must search

  IF password has no number:
    STOP and return "Must include a number"
  // Same principle — expands the keyspace

  Check if email already exists in the database
  IF it exists:
    STOP and return "Email already registered"
  // Prevents duplicate accounts and leaking
  // whether an email is registered (generic message)

  Create a random salt, unique to this user
  // Salt ensures identical passwords produce
  // different hashes, defeating rainbow tables

  Hash the password with Argon2id using that salt
  // Argon2id is slow (~1s) and memory-hard —
  // GPUs and ASICs can't efficiently brute-force it

  Store the email, salt, and hash in the database
  // Never store the plain password — if the DB
  // is breached, the original cannot be recovered

  Return "Account created successfully"

## Section 2: Login

function logIn(email, password):
  // Names the login steps so they can be reused

  Find the user by email
  // We need their stored salt and hash
  IF no user is found:
    STOP and return "Invalid email or password"
  // Vague on purpose: don't reveal which was wrong

  Get that user's stored salt and hash
  // Needed to repeat the hashing from sign-up
  Hash the typed password with Argon2id
     and the stored salt
  // Same password + same salt = same hash
  Compare the new hash with the stored hash
     using constant-time comparison
  // Stops attackers learning from response timing
  IF they do not match:
    STOP and return "Invalid email or password"
  // Wrong password gets the same vague reply

  Create a session object containing:
    user ID, role, login time, expiry time
  // Records who is logged in; expiry limits
  // how long a stolen session stays useful
  Generate a long, random session ID
  // Must be impossible to guess
  Store the session on the server,
     keyed by that session ID
  // The sensitive data never leaves the server
  Send Set-Cookie: session_id=<id>;
     HttpOnly; Secure; SameSite=Strict
  // HttpOnly: JavaScript can't read the cookie
  // Secure: sent over HTTPS only
  // SameSite=Strict: not sent on requests
  // started by other sites (limits CSRF)
  Return "Login successful"
  // Confirms to the user they are in

## Section 3: Logout

function logOut(request):
  // Names the logout steps

  Get the session ID from the request's cookie
  // Tells us which session to end

  Delete that session from the server store
  // The old ID now opens nothing, even if
  // someone has copied it

  Send Set-Cookie: session_id=;
     Expires=<a past date>;
     HttpOnly; Secure; SameSite=Strict
  // Removes the useless cookie from the browser.
  // Both steps matter: clearing only the cookie
  // leaves the session alive on the server

  Return "Logged out successfully"
  // Confirms the session has ended  

## Section 4: Written Explanation

HTTP is stateless: the server does not remember
previous requests. It is like a forgetful waiter
who forgets your order each time you call him back.

A session is a temporary server-side record of who
you are, and it gives stateless HTTP a memory. It
works like a clinic wristband: the number on it
points to your file, which stays with the clinic.

A cookie carries the session ID, a random lookup
key, between the browser and the server. Like a
festival stamp, it is shown again so you do not
have to buy a new ticket. It never carries the
session data itself.

Three flags protect the cookie. HttpOnly stops
JavaScript from reading it. Secure means it is sent
only over HTTPS, an encrypted connection. SameSite=
Strict stops it being sent on requests started by
other sites, which helps prevent CSRF.

Passwords are never stored in plaintext, because a
breach would expose them all. Encryption is not
ideal either, because anyone with the key can
reverse it. Hashing is one-way, like a lockbox you
can put things into but never take them out of.

A salt is a unique random value added to each
password before hashing. Two users with the same
password then get different hashes, which defeats
precomputed rainbow tables.

Argon2id is the recommended algorithm. It is
deliberately slow and memory-hard, which makes
guessing expensive even with GPUs. It won the
Password Hashing Competition in 2015. MD5 and
SHA-256 are fast general-purpose hashes, not
designed for storing passwords. 

## Section 5: POPIA

A company that stores plaintext passwords and is
breached has likely failed Condition 7, Security
Safeguards. Under section 22 it must notify the
Information Regulator and the affected users as
soon as reasonably possible. The Regulator can
investigate and issue an enforcement notice.
Ignoring that notice is an offence, with a fine of
up to R10 million, imprisonment of up to 10 years,
or both. Salted Argon2id hashing reduces the harm,
because the original passwords are not exposed.

