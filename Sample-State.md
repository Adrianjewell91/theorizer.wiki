# Sample State

````javascript
{ 
    entities: {
        search: {
            1: {title: 'fur elise', id: 1}, 
            2: {title:'Clair de lune', id: 2}
        },

        currentScore: {
            id: 2, 
            title: 'Clair de lune'
        }
    },

    session: {
        currentUser: {username: "AdrianStudent", id: '10'}
    },

    ui: {
        loading: false
    },

    errors: {   
        session: [],
        uploadForm: [],
    }
}
````