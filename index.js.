require('dotenv').config();
const { Telegraf, Markup } = require('telegraf');
const mongoose = require('mongoose');

const bot = new Telegraf(process.env.BOT_TOKEN);

mongoose.connect(process.env.MONGO_URI)
    .then(() => console.log('DB Connected'))
    .catch(err => console.log('DB Error:', err));

bot.start((ctx) => {
    ctx.reply(
        '🎮 *Магазин Робуксов*\n\nЛучшие цены, автоматическая выдача.',
        {
            parse_mode: 'Markdown',
            ...Markup.inlineKeyboard([
                [Markup.button.callback('🛒 Купить Робуксы', 'shop_buy')],
                [Markup.button.callback('👤 Профиль', 'shop_profile')]
            ])
        }
    );
});

bot.action('shop_buy', (ctx) => {
    ctx.editMessageText('Выберите номинал:', Markup.inlineKeyboard([
        [Markup.button.callback('400 R$ — 350 руб', 'buy_400')],
        [Markup.button.callback('800 R$ — 700 руб', 'buy_800')],
        [Markup.button.callback('« Назад', 'shop_back')]
    ]));
});

bot.action('shop_back', (ctx) => {
    ctx.editMessageText('🎮 *Магазин Робуксов*\n\nГлавное меню:', {
        parse_mode: 'Markdown',
        ...Markup.inlineKeyboard([
            [Markup.button.callback('🛒 Купить Робуксы', 'shop_buy')],
            [Markup.button.callback('👤 Профиль', 'shop_profile')]
        ])
    });
});
