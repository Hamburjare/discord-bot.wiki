## Usage
1. To restart the bot run the following command in the root directory of the project
```bash
docker-compose up -d --no-deps --build
```
2. To stop the bot run the following command in the root directory of the project
```bash
docker-compose down
```
3. To add new commands
   1. Create new file in `commands` directory
   2. Copy the following code to the file

   ```js
   const { EmbedBuilder, ApplicationCommandType } = require('discord.js');
   module.exports = {
      name: '',
      description: "",
      type: ApplicationCommandType.ChatInput,
      


      run: async (client, interaction) => {

      }

   };
   ```
   3. Replace `name` with the name of the command
   4. Replace `description` with the description of the command
   5. Add options if you want to under `type`
   ```js 
   options: [
        {
            name: '',
            description: '',
            required: true or false,
        }
    ],
   ```
   6. Put the code you want to execute when the command is called in the `run` function 
   [Discord.js documentation](https://discord.js.org/#/docs/discord.js/main/general/welcome)
   7. Save the file
   8. Restart the bot to apply the changes (see [Usage](#usage) step 1)