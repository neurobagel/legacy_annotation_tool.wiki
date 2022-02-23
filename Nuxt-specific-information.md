## Nested components directories
By default, Nuxt expects components in the `/components` directory (at app root).
We can use subdirectories in there, but then the subdirectory becomes part of the component names: https://nuxtjs.org/docs/directory-structure/components/#nested-directories

example:
```bash
.
├── mycomponent1.vue
└── nav
    └── mycomponent2.vue
```

Then we would use these as:
`<mycomponent1></mycomponent1>` and `<nav-mycomponent2></nav-mycomponent2>` respectively.