```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: lauren@gmail.com,
                first_name: Lauren
            },
            12: {
                id: 12,
                email: harry@gmail.com,
                first_name: Harry
            },
            23: {
                id: 23,
                email: kristine@gmail.com,
                first_name: Kristine
            },
            34: {
                id: 34,
                email: thomas@gmail.com,
                first_name: Thomas
            },
            45: {
                id: 45,
                email: abby@gmail.com,
                first_name: Abby
            }
        },

        products: {
            35: {
                id: 35,
                name: "Cute & Delicious Unicorn Macarons",
                description: "Aesthetically pleasing and mouth watering macarons you must try!",
                price: 25.00,
                reviews_ids: [60, 111]
            },
            46: {
                id: 46,
                name: "Customized iPhone Case"
                description: "Customize your case with your pets face!",
                price: 45.00,
                reviews_id: [1, 5, 3]
            },
            57: {
                id: 57,
                name: "Assorted Succulent",
                description: "A variety of highest quality succulent.",
                price: 30.00,
                reviews_id: [7, 10, 15]              
            }
        },

        shopping cart: {
            10: {
                id: 10,
                quantity: 2,
                buyer_id: 23,
                product_id: [57, 35]
            },
            25: {
                id: 25,
                quantity: 3,
                buyer_id: 34,
                product_id: [35, 46, 46]
            },
            7: {
                id: 7,
                quantity: 1,
                buyer_id: 1,   
                product_id: 46
            }
        },

        reviews: {
            60: {
                id: 60,
                body: "The macarons were amazing, but some of them were cracked :( .",
                rating: 4,
                author_id: 34,
                product_id: 57
            },
            111: {
                id: 111,
                body: "Arrived Late, but they were good.",
                rating: 2,
                author_id: 23,
                product_id: 57
            },
            79: {
                id: 79,
                body: "Used it for a month and the picture started to fade already.",
                rating: 2.5,
                author_id: 45,
                product_id: 35
            },
            88: {
                id: 88,
                body: "Got it for a friend and she loved it! Might get some for myself too.",
                rating: 5
                author_id: 12,
                product_id: 46
            }
        },
    },

    ui: {
        loading: true/false
    },

    errors: {
        login: ["Incorrect email or password. Try again."],
        productForm: ["Name/description/price cannot be blank."],
        reviewForm: ["Review cannot be blank. Rating is required."]
    },

    session: { currentUserId: 1 }
}
```