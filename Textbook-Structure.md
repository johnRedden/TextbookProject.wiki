> [Wiki](Home) ▸ **Core Structure**

This section of the wiki is to describe the structure of a textbook and it's many parts. As the name implies, this is only the core functionality. Additional modules are:

- [Images](Image Reference)

All of these structures implement Retrievable. More information about this can be found among that project's [documentation](https://godoc.org/github.com/Esseh/retrievable).

## Catalogs

```go
type Catalog struct {
    Title       string
    Version     float64 `datastore:",noindex"`
    Company     string
    Description template.HTML `datastore:",noindex"`
    ID int64 `datastore:"-"`
}
```

A Catalog is a structure who has a Title, Version, Company, Description, and an internal ID. This is the root of all objects built and has no structure above it.

It's functionality is, just as with a common catalog, a grouping of books by some topic or goal.

## Books

```go
type Book struct {
    Title       string
    Version     float64 `datastore:",noindex"`
    Author      string
    Tags        string
    Description template.HTML `datastore:",noindex"`
    Parent      int64
    ID          int64 `datastore:"-"`
}
```

A book is a child of Catalog in that it is one published text. It has a Title, Version, Author, Tags, Description, Parent ID(in catalog), and an internal ID. This is the root of an Authors work and has sub structures under it.

It's functionality is as a binding to all the structures defined below. A book knows itself by Title, ID, Author, and Parent catalog.

## Chapters

```go
type Chapter struct {
    Title       string
    Version     float64       `datastore:",noindex"`
    Description template.HTML `datastore:",noindex"`
    Order       int
    Parent      int64
    ID          int64 `datastore:"-"`
}
```

A chapter is a child of book in that it is one sub-section of a book's topics. It has Title, Version, Description, Parent ID(in book), and an internal ID.

It's functionality is as a topical binding to all structures defined below. A chapter knows itself by Title, ID, and Parent. It also knows vague information about itself in context of its siblings through order. A chapter holds no meaning outside of the confines of a book.

## Sections

```go
type Section struct {
    Title       string
    Version     float64       `datastore:",noindex"`
    Description template.HTML `datastore:",noindex"`
    Order       int
    Parent      int64
    ID          int64 `datastore:"-"`
}
```

A section if a child of chapter in that it is one sub-section of a chapter's topic. It has Title, Version, Description, Parent ID(in chapter), and an internal ID.

It's functionality is as a functional binding to all structures defined below. A section knows itself by Title, ID, and Parent. It knows vague information about its siblings through order. A section holds no meaning outside of the confines of a chapter.

## Objectives

```go
type Objective struct {
    Title        string
    Version      float64 `datastore:",noindex"`
    Author       string
    Order        int
    Content      template.HTML `datastore:",noindex"`
    KeyTakeaways template.HTML `datastore:",noindex"`
    Parent       int64
    ID           int64 `datastore:"-"`
}
```

An objective is a child of section in that it is one key aspect or goal in the understanding of section's topic. It has Title, Version, Author, Content, Key Takeaways, Parent (in section), and an internal ID.

It's functionality is as a small learning topic within the confines of everything above it. An objective knows itself by Title, Author, Parent, and ID. It has some meaning outside of the confines of a section but little outside of a book.

## Exercises

```go
type Exercise struct {
    Instruction string
    Question    template.HTML `datastore:",noindex"`
    Solution    template.HTML `datastore:",noindex"`
    Answer      template.HTML `datastore:",noindex"`
    Order       int
    Parent      int64
    ID          int64 `datastore:"-"`
}
```

An Exercise is a child of objective in that it is one problem to demonstrate or teach the learning topic of objective. It has Instruction, Question, Solution,Answer,Order, Parent (in objective), and an internal ID.

It's functionality is as a small example of the topic above it. An exercise knows itself by Instruction, Parent, and ID. It holds little meaning outside of an objective.
