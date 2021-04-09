## Design Folders
[Art, wireframes, logo, favicon](https://drive.google.com/drive/folders/1cW2XqQh9Nf2FC1ZIDgM89QxAPL8XT6EW?usp=sharing)

## Color Palette
* Background --isabelline: #f7f4f3 ff;
* Text --dark-liver: #564d4a ff;
* Accent 1 --old-mauve: #5b2333 ff;
* Accent 2 --rosso-corsa: #d31e0d ff;

## Seeders
```
"use strict";

const faker = require("faker");
const bcrypt = require("bcryptjs");

module.exports = {
  up: async (queryInterface, Sequelize) => {
    const users = await queryInterface.bulkInsert(
          "Users",
          [
            {
              username: faker.internet.userName(),
              emailAddress: faker.internet.email(),
              firstName: faker.name.firstName(),
              lastName: faker.name.lastName(),
              profilePicURL: faker.image.imageURL(),
              hashedPW: bcrypt.hashSync(faker.internet.password()),
              createdAt: new Date(),
              updatedAt: new Date(),
            },
          /////// Copy and paste as needed \\\\\\\
          ],
          { returning: true }
        );

    const products = await queryInterface.bulkInsert(
          "Products",
          [
            {
              name: faker.commerce.productName(),
              photoURL: faker.image.imageURL(),
              summary: faker.lorem.sentence(),
              description: faker.commerce.productDescription(),
              userId: users[0].id,
              createdAt: new Date(),
              updatedAt: new Date(),
            },
          /////// Copy and paste as needed, change userId index so all users have products \\\\\\\
          ],
          { returning: true }
        );

    return queryInterface.bulkInsert(
          "Comments",
          [
            {
              content: faker.lorem.sentences(),
              userId: users[0].id,
              productId: products[0].id,
              createdAt: new Date(),
              updatedAt: new Date(),
            },
          /////// Copy and paste as needed, change userId & productId index so all users & products have comments \\\\\\\
          ],
          { returning: true }
        );
    },

  down: async (queryInterface, Sequelize) => {
    await queryInterface.bulkDelete("Comments", null, {});
    await queryInterface.bulkDelete("Products", null, {});
    return queryInterface.bulkDelete("Users", null, {});
  },
};
```


