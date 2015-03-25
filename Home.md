# Telosys Tools DSL

## Syntax

```
Employee {
	id : integer {@Id}; // the id
	firstName : string ;
	birthDate : date ;
	country : Country ;
}

Country {
	code: string {@Id}; // the id
	label: string ;
}
```
