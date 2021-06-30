## The Frustration

Say that I have a struct acting as a Holochain entry type, like

```rust
#[hdk_entry(id = "goal")]
#[derive(Clone, PartialEq)]
pub struct Goal {
  pub hierarchy: Hierarchy,
}

#[derive(Serialize, Deserialize, Debug, SerializedBytes, Clone, PartialEq)]
pub enum Hierarchy {
  Root,
  Trunk,
  Branch,
  Leaf,
  NoHierarchy,
}
```

When encoded with [msgpack](https://msgpack.org/) and [serde](https://serde.rs/) (`serde` is where `Serialize` and `Deserialize` derived traits come from), which is what automatically happens when being passed as data over a Zome function call, a `Goal` struct will come out the other end (in Javascript at least) by default looking like this:

```javascript
{
  hierarchy: { Root: null}
}
```

This is awkward, as there are no contents nested within "Root". It just becomes a weird data structure that is hard to match against which is probably what you want to do with an enum.

I would rather see this come out:
```javascript
{
  hierarchy: "Root"
}
```
where the enum variant comes through as a string in Javascript.

## A Solution

[Serde seemed to have no out-of-the-box solution to this problem](https://serde.rs/enum-representations.html), despite there being a number of different enum representations under discussion there.

One solution involves code that certainly feels like a lot of boilerplate, but at least in doing it solves a pain point on the other side. 

```rust
#[derive(Debug, Serialize, Deserialize, SerializedBytes, Clone, PartialEq)]
pub struct UIEnum(String);

#[derive(Serialize, Deserialize, Debug, SerializedBytes, Clone, PartialEq)]
#[serde(from = "UIEnum")]
#[serde(into = "UIEnum")]
pub enum Hierarchy {
  Root,
  Trunk,
  Branch,
  Leaf,
  NoHierarchy,
}
impl From<UIEnum> for Hierarchy {
  fn from(ui_enum: UIEnum) -> Self {
    match ui_enum.0.as_str() {
      "Root" => Self::Root,
      "Trunk" => Self::Trunk,
      "Branch" => Self::Branch,
      "Leaf" => Self::Leaf,
      _ => Self::NoHierarchy,
    }
  }
}
impl From<Hierarchy> for UIEnum {
  fn from(hierarchy: Hierarchy) -> Self {
    Self(hierarchy.to_string())
  }
}
impl fmt::Display for Hierarchy {
  fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
    write!(f, "{:?}", self)
  }
}
```

This solution covers any case where serialization and deserialization by Holochain of a `Hierarchy` struct will occur, by these magic lines in particular:
```rust
#[serde(from = "UIEnum")]
#[serde(into = "UIEnum")]
```

They specify an alternative data structure for `serde` to attempt to convert to and from during serialization. Since `UIEnum` looks like this:
```rust
pub struct UIEnum(String);
```
and serde will flatten out the tuple wrapper `()` and ignore it, we now only need a way to convert TO and FROM `UIEnum` and `Hierarchy`. These blocks perform that:
```rust
impl From<UIEnum> for Hierarchy {
  ...
}
impl From<Hierarchy> for UIEnum {
  ...
}
```

Finally, just so we don't have to write individual match cases from the `enum` to a `str`, we add this:
```rust
impl fmt::Display for Hierarchy {
  fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
    write!(f, "{:?}", self)
  }
}
```

### Outcome

We can now use `Hierarchy` anywhere in our data structures that serialize and know it will do so consistently, as well as handle deserialization from the client in the same way:
```rust
#[hdk_entry(id = "goal")]
#[derive(Clone, PartialEq)]
pub struct Goal {
  pub hierarchy: Hierarchy,
}
```

When we serialize a Goal, which happens automatically for Zome function call responses, we now get:
```javascript
{
  hierarchy: "Root"
}
```
on the caller/client side, like we wanted! It will also deserialize correctly from that same data structure.


> This technique could be applied more generally to data you want to appear differently in the client side code for whatever reason. 

> If you can tell me how to eliminate this line I'll be grateful:
```rust
_ => Self::NoHierarchy,
```
> It has to do with using a `match` statement against an arbitrary `str`. 





