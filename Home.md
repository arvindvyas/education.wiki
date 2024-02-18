Welcome to the education wiki!

How to call courses list 

`curl --location --request GET 'http://localhost:3000/api/v1/courses'`


How to create the courses

`curl --location --request POST 'http://localhost:3000/api/v1/courses/' \`
`--header 'Content-Type: application/json' \`
`--data-raw '{`
    `"course": {`
      `"name": "test",`
      `"tutors_attributes": [`
        `{`
          `"name": "John Doe"`
        `},`
        `{`
          `"name": "Jane Doe"`
        `}`
      `]`
    `}`
  `}'`


