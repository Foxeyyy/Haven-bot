const { Client, GatewayIntentBits, SlashCommandBuilder, EmbedBuilder, PermissionFlagsBits } = require('discord.js');
const client = new Client({ 
    intents: [
        GatewayIntentBits.Guilds, 
        GatewayIntentBits.GuildMessages, 
        GatewayIntentBits.MessageContent,
        GatewayIntentBits.GuildMembers
    ] 
});

// Bot Configuration
const BOT_CONFIG = {
    name: 'MyBot',
    description: 'A multifunctional Discord bot with moderation, fun commands and server stats!',
    status: 'online',
    activityType: 'PLAYING',
    activityText: 'with my awesome server!',
    logChannel: 'mod-logs'
};

client.once('ready', () => {
    console.log(`✅ ${client.user.tag} is now online!`);
    
    // Set bot activity
    client.user.setPresence({
        activities: [{
            name: BOT_CONFIG.activityText,
            type: BOT_CONFIG.activityType
        }],
        status: BOT_CONFIG.status
    });
    
    registerSlashCommands();
});

// Slash Commands Registration
async function registerSlashCommands() {
    const commands = [];
    
    
    commands.push(
        new SlashCommandBuilder()
            .setName('ban')
            .setDescription('Ban a user from the server')
            .addUserOption(option => 
                option.setName('user')
                    .setDescription('User to ban')
                    .setRequired(true))
            .addStringOption(option =>
                option.setName('reason')
                    .setDescription('Reason for ban')
                    .setRequired(false))
            .setDefaultMemberPermissions(PermissionFlagsBits.BanMembers)
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('kick')
            .setDescription('Kick a user from the server')
            .addUserOption(option => 
                option.setName('user')
                    .setDescription('User to kick')
                    .setRequired(true))
            .addStringOption(option =>
                option.setName('reason')
                    .setDescription('Reason for kick')
                    .setRequired(false))
            .setDefaultMemberPermissions(PermissionFlagsBits.KickMembers)
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('timeout')
            .setDescription('Timeout a user for specified duration')
            .addUserOption(option => 
                option.setName('user')
                    .setDescription('User to timeout')
                    .setRequired(true))
            .addIntegerOption(option =>
                option.setName('duration')
                    .setDescription('Duration in minutes')
                    .setRequired(true))
            .addStringOption(option =>
                option.setName('reason')
                    .setDescription('Reason for timeout')
                    .setRequired(false))
            .setDefaultMemberPermissions(PermissionFlagsBits.ModerateMembers)
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('warn')
            .setDescription('Warn a user')
            .addUserOption(option => 
                option.setName('user')
                    .setDescription('User to warn')
                    .setRequired(true))
            .addStringOption(option =>
                option.setName('reason')
                    .setDescription('Reason for warning')
                    .setRequired(true))
            .setDefaultMemberPermissions(PermissionFlagsBits.ManageMessages)
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('purge')
            .setDescription('Delete multiple messages')
            .addIntegerOption(option =>
                option.setName('amount')
                    .setDescription('Number of messages to delete (1-100)')
                    .setRequired(true)
                    .setMinValue(1)
                    .setMaxValue(100))
            .setDefaultMemberPermissions(PermissionFlagsBits.ManageMessages)
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('lock')
            .setDescription('Lock the current channel')
            .addStringOption(option =>
                option.setName('reason')
                    .setDescription('Reason for locking')
                    .setRequired(false))
            .setDefaultMemberPermissions(PermissionFlagsBits.ManageChannels)
    );
    
    commands.push(
        new SlashCommandBuilder()
            .setName('unlock')
            .setDescription('Unlock the current channel')
            .addStringOption(option =>
                option.setName('reason')
                    .setDescription('Reason for unlocking')
                    .setRequired(false))
            .setDefaultMemberPermissions(PermissionFlagsBits.ManageChannels)
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('meme')
            .setDescription('Get a random meme')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('joke')
            .setDescription('Get a random joke')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('8ball')
            .setDescription('Ask the magic 8-ball a question')
            .addStringOption(option =>
                option.setName('question')
                    .setDescription('Your question')
                    .setRequired(true))
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('rps')
            .setDescription('Play rock paper scissors')
            .addStringOption(option =>
                option.setName('choice')
                    .setDescription('Your choice')
                    .setRequired(true)
                    .addChoices(
                        { name: '🪨 Rock', value: 'rock' },
                        { name: '📄 Paper', value: 'paper' },
                        { name: '✂️ Scissors', value: 'scissors' }
                    ))
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('trivia')
            .setDescription('Start a trivia question')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('cat')
            .setDescription('Get a random cat picture')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('dog')
            .setDescription('Get a random dog picture')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('quote')
            .setDescription('Get an inspirational quote')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('membercount')
            .setDescription('Show the current member count')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('online')
            .setDescription('Show online member count')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('serverinfo')
            .setDescription('Show server information')
    );
    commands.push(
        new SlashCommandBuilder()
            .setName('userinfo')
            .setDescription('Show user information')
            .addUserOption(option =>
                option.setName('user')
                    .setDescription('User to get info about')
                    .setRequired(false))
    );
    
    try {
        console.log('🔄 Registering slash commands...');
        await client.application.commands.set(commands);
        console.log('✅ Slash commands registered successfully!');
    } catch (error) {
        console.error('❌ Error registering commands:', error);
    }
}

client.on('interactionCreate', async interaction => {
    if (!interaction.isChatInputCommand()) return;
    
    const { commandName } = interaction;
    
    try {
        
        if (commandName === 'ban') {
            const user = interaction.options.getUser('user');
            const reason = interaction.options.getString('reason') || 'No reason provided';
            
            try {
                await interaction.guild.members.ban(user, { reason });
                
                const embed = new EmbedBuilder()
                    .setColor('#ed4245')
                    .setTitle('🔨 User Banned')
                    .addFields(
                        { name: 'User', value: `${user.tag} (${user.id})`, inline: true },
                        { name: 'Moderator', value: interaction.user.tag, inline: true },
                        { name: 'Reason', value: reason, inline: false }
                    )
                    .setTimestamp();
                
                await interaction.reply({ embeds: [embed] });
                await logModeration(interaction.guild, 'Ban', user, interaction.user, reason);
            } catch (error) {
                await interaction.reply({ content: 'Failed to ban user. Check permissions.', ephemeral: true });
            }
        }
        if (commandName === 'kick') {
            const user = interaction.options.getUser('user');
            const member = interaction.guild.members.cache.get(user.id);
            const reason = interaction.options.getString('reason') || 'No reason provided';
            
            try {
                await member.kick(reason);
                
                const embed = new EmbedBuilder()
                    .setColor('#faa81a')
                    .setTitle('👢 User Kicked')
                    .addFields(
                        { name: 'User', value: `${user.tag} (${user.id})`, inline: true },
                        { name: 'Moderator', value: interaction.user.tag, inline: true },
                        { name: 'Reason', value: reason, inline: false }
                    )
                    .setTimestamp();
                
                await interaction.reply({ embeds: [embed] });
                await logModeration(interaction.guild, 'Kick', user, interaction.user, reason);
            } catch (error) {
                await interaction.reply({ content: 'Failed to kick user. Check permissions.', ephemeral: true });
            }
        }
        if (commandName === 'timeout') {
            const user = interaction.options.getUser('user');
            const member = interaction.guild.members.cache.get(user.id);
            const duration = interaction.options.getInteger('duration');
            const reason = interaction.options.getString('reason') || 'No reason provided';
            
            try {
                await member.timeout(duration * 60 * 1000, reason);
                
                const embed = new EmbedBuilder()
                    .setColor('#5865f2')
                    .setTitle('🔇 User Timed Out')
                    .addFields(
                        { name: 'User', value: `${user.tag} (${user.id})`, inline: true },
                        { name: 'Duration', value: `${duration} minutes`, inline: true },
                        { name: 'Moderator', value: interaction.user.tag, inline: true },
                        { name: 'Reason', value: reason, inline: false }
                    )
                    .setTimestamp();
                
                await interaction.reply({ embeds: [embed] });
                await logModeration(interaction.guild, 'Timeout', user, interaction.user, reason);
            } catch (error) {
                await interaction.reply({ content: 'Failed to timeout user. Check permissions.', ephemeral: true });
            }
        }
        if (commandName === 'warn') {
            const user = interaction.options.getUser('user');
            const reason = interaction.options.getString('reason');
            
            const embed = new EmbedBuilder()
                .setColor('#faa81a')
                .setTitle('⚠️ User Warned')
                .addFields(
                    { name: 'User', value: `${user.tag} (${user.id})`, inline: true },
                    { name: 'Moderator', value: interaction.user.tag, inline: true },
                    { name: 'Reason', value: reason, inline: false }
                )
                .setTimestamp();
            
            await interaction.reply({ embeds: [embed] });
            await logModeration(interaction.guild, 'Warn', user, interaction.user, reason);
        }
        if (commandName === 'purge') {
            const amount = interaction.options.getInteger('amount');
            
            try {
                const messages = await interaction.channel.bulkDelete(amount, true);
                
                const embed = new EmbedBuilder()
                    .setColor('#3ba55d')
                    .setTitle('🗑️ Messages Deleted')
                    .setDescription(`Successfully deleted ${messages.size} messages.`)
                    .setTimestamp();
                
                await interaction.reply({ embeds: [embed], ephemeral: true });
                await logModeration(interaction.guild, 'Purge', null, interaction.user, `Deleted ${messages.size} messages in #${interaction.channel.name}`);
            } catch (error) {
                await interaction.reply({ content: 'Failed to delete messages. They might be too old.', ephemeral: true });
            }
        }
        if (commandName === 'lock') {
            const reason = interaction.options.getString('reason') || 'No reason provided';
            
            try {
                await interaction.channel.permissionOverwrites.edit(interaction.guild.roles.everyone, {
                    SendMessages: false
                });
                
                const embed = new EmbedBuilder()
                    .setColor('#ed4245')
                    .setTitle('🔒 Channel Locked')
                    .setDescription(`This channel has been locked by ${interaction.user.tag}`)
                    .addFields({ name: 'Reason', value: reason })
                    .setTimestamp();
                
                await interaction.reply({ embeds: [embed] });
            } catch (error) {
                await interaction.reply({ content: 'Failed to lock channel.', ephemeral: true });
            }
        }
        
        if (commandName === 'unlock') {
            const reason = interaction.options.getString('reason') || 'No reason provided';
            
            try {
                await interaction.channel.permissionOverwrites.edit(interaction.guild.roles.everyone, {
                    SendMessages: null
                });
                
                const embed = new EmbedBuilder()
                    .setColor('#3ba55d')
                    .setTitle('🔓 Channel Unlocked')
                    .setDescription(`This channel has been unlocked by ${interaction.user.tag}`)
                    .addFields({ name: 'Reason', value: reason })
                    .setTimestamp();
                
                await interaction.reply({ embeds: [embed] });
            } catch (error) {
                await interaction.reply({ content: 'Failed to unlock channel.', ephemeral: true });
            }
        }
        if (commandName === 'meme') {
            const embed = new EmbedBuilder()
                .setColor('#faa81a')
                .setTitle('😂 Random Meme')
                .setDescription('Here is a funny meme for you!')
                .setImage('https://i.imgflip.com/1bij.jpg')
                .setTimestamp();
                
            await interaction.reply({ embeds: [embed] });
        }
        if (commandName === 'joke') {
            const jokes = [
                "Why don't scientists trust atoms? Because they make up everything!",
                "Why did the scarecrow win an award? He was outstanding in his field!",
                "Why don't eggs tell jokes? They'd crack each other up!",
                "What do you call a fake noodle? An impasta!",
                "Why did the math book look so sad? Because it was full of problems!"
            ];
            const randomJoke = jokes[Math.floor(Math.random() * jokes.length)];
            
            const embed = new EmbedBuilder()
                .setColor('#3ba55d')
                .setTitle('😄 Random Joke')
                .setDescription(randomJoke)
                .setTimestamp();
                
            await interaction.reply({ embeds: [embed] });
        }
        if (commandName === '8ball') {
            const question = interaction.options.getString('question');
            const responses = [
                "It is certain", "Reply hazy, try again", "Don't count on it",
                "It is decidedly so", "Ask again later", "My reply is no",
                "Without a doubt", "Better not tell you now", "My sources say no",
                "Yes definitely", "Cannot predict now", "Outlook not so good",
                "You may rely on it", "Concentrate and ask again", "Very doubtful"
            ];
            const response = responses[Math.floor(Math.random() * responses.length)];
            
            const embed = new EmbedBuilder()
                .setColor('#5865f2')
                .setTitle('🎱 Magic 8-Ball')
                .addFields(
                    { name: 'Question', value: question, inline: false },
                    { name: 'Answer', value: response, inline: false }
                )
                .setTimestamp();
                
            await interaction.reply({ embeds: [embed] });
        }
        if (commandName === 'rps') {
            const userChoice = interaction.options.getString('choice');
            const choices = ['rock', 'paper', 'scissors'];
            const botChoice = choices[Math.floor(Math.random() * choices.length)];
            
            let result;
            if (userChoice === botChoice) {
                result = "It's a tie! 🤝";
            } else if (
                (userChoice === 'rock' && botChoice === 'scissors') ||
                (userChoice === 'paper' && botChoice === 'rock') ||
                (userChoice === 'scissors' && botChoice === 'paper')
            ) {
                result = 'You win! 🎉';
            } else {
                result = 'I win! 🤖';
            }
            
            const embed = new EmbedBuilder()
                .setColor('#faa81a')
                .setTitle('✂️ Rock Paper Scissors')
                .addFields(
                    { name: 'Your Choice', value: userChoice, inline: true },
                    { name: 'My Choice', value: botChoice, inline: true },
                    { name: 'Result', value: result, inline: false }
                )
                .setTimestamp();
                
            await interaction.reply({ embeds: [embed] });
        }
        if (commandName === 'trivia') {
            const questions = [
                { question: "What is the capital of France?", answer: "Paris" },
                { question: "What is 2 + 2?", answer: "4" },
                { question: "What color do you get when you mix blue and yellow?", answer: "Green" }
            ];
            const randomQuestion = questions[Math.floor(Math.random() * questions.length)];
            
            const embed = new EmbedBuilder()
                .setColor('#5865f2')
                .setTitle('🧠 Trivia Question')
                .setDescription(randomQuestion.question)
                .setFooter({ text: 'Answer will be revealed in 10 seconds!' })
                .setTimestamp();
                
            await interaction.reply({ embeds: [embed] });
            
            setTimeout(async () => {
                const answerEmbed = new EmbedBuilder()
                    .setColor('#3ba55d')
                    .setTitle('✅ Answer')
                    .setDescription(`The answer was: **${randomQuestion.answer}**`)
                    .setTimestamp();
                    
                await interaction.followUp({ embeds: [answerEmbed] });
            }, 10000);
        }
        if (commandName === '