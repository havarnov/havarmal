# Name

`havamal` is a play on [Hávamál](https://en.wikipedia.org/wiki/H%C3%A1vam%C3%A1l) and my name, Håvar. `mál` is roughly language in old norse, an old scandinavian language.

# Ideas

* dependently typed
* explicit throws in function declerations (checked exceptions)

```hm
struct NonNegativeInt : Int
where
  Range<0, Int.MaxValue>;

struct User
{
  String Name { get; }
  NonNegativeInt Age { get; }
}
where
  Name.Length: (i) => i > 0 && i <= 50,
  Name: n => n == "Håvar" || n == "Nøvik";

struct CreateUserException : Exception;

fn CreateUser(Int age) -> User throws CreateUserException
{
  try
  {
    return new User
    {
      Name = "hello",
      Age = new NonNegativeInt(10),
    };
  }
  // Maybe this could be unnecessary due to static values.
  catch (NonNegativeIntConstraintException)
  {
    throw new CreateUserException();
  }
  catch (UserConstraintException)
  {
    throw new CreateUserException();
  }
  // Alternative
  catch (ConstraintException e) where (e.Type == typeof<NonNegativeInt>)
  {
    throw new CreateUserException();
  }
  catch (ConstraintException e) where (e.Type == typeof<User>)
  {
    throw new CreateUserException();
  }
}

fn IncrementAgeNoThrows(this User user) -> User
{
  try
  {
    return user with { Age = user.Age + 1, };
  }
  catch (NonNegativeIntConstraintException)
  {
    return user;
  }
}

fn IncrementAge(this User user) -> User throws NonNegactiveIntConstraintException
{
  return user with { Age = user.Age + 1, };
}

fn DecrementAge(this User user) -> User throws NonNegactiveIntConstraintException
{
  return user with { Age = user.Age - 1, };
}

fn main() -> Int throws Exception
{
  let user = CreateUser(10);
  let user = user.IncrementAge();

  // throws UserConstraintException, since neither name or age is set.
  let userDeserialized = Json.Deserialize<User>("{}");

  return 0;
}
```
