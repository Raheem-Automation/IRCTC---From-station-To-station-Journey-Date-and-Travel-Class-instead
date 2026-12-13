# IRCTC---From-station-To-station-Journey-Date-and-Travel-Class-instead

import { test, expect } from '@playwright/test';

test('IRCTC Train Search Automation', async ({ page }) => {

    test.setTimeout(180000);

    // ==================================
    // CHANGE YOUR JOURNEY DETAILS HERE
    // ==================================

    const journey = {
        from: 'HYB',
        to: 'VSKP',
        date: '15-01-2027',
        travelClass: '3A'
    };

    // Available classes:
    // SL  = Sleeper
    // 3A  = AC 3 Tier
    // 2A  = AC 2 Tier
    // 1A  = AC First Class
    // 3E  = AC 3 Economy
    // CC  = Chair Car
    // EC  = Executive Chair Car

    // ==================================
    // STEP 1: OPEN IRCTC
    // ==================================

    await page.goto(
        'https://www.irctc.co.in/nget/train-search'
    );

    await expect(page).toHaveURL(/irctc\.co\.in/);

    console.log('IRCTC opened');

    // ==================================
    // STEP 2: LOGIN MANUALLY
    // ==================================

    console.log('Complete login and CAPTCHA manually');

    await page.pause();

    // ==================================
    // STEP 3: SET FROM STATION
    // ==================================

    const fromInput = page.locator(
        'input[placeholder*="From"]'
    );

    await fromInput.fill(journey.from);

    await page.pause();

    // Select the correct station from the suggestions manually.

    // ==================================
    // STEP 4: SET TO STATION
    // ==================================

    const toInput = page.locator(
        'input[placeholder*="To"]'
    );

    await toInput.fill(journey.to);

    await page.pause();

    // Select the correct destination from suggestions manually.

    // ==================================
    // STEP 5: SET JOURNEY DATE
    // ==================================

    console.log('Journey date:', journey.date);

    // Use the IRCTC date picker manually
    // if the date field does not accept direct input.

    // ==================================
    // STEP 6: SELECT CLASS
    // ==================================

    console.log('Travel class:', journey.travelClass);

    // Choose SL, 3A, 2A, etc. from the
    // actual IRCTC class selection.

    // ==================================
    // STEP 7: REVIEW SEARCH DETAILS
    // ==================================

    console.log('From:', journey.from);
    console.log('To:', journey.to);
    console.log('Date:', journey.date);
    console.log('Class:', journey.travelClass);

    await page.screenshot({
        path: 'irctc-search.png',
        fullPage: true
    });

    console.log('Search details prepared');

});

Change your journey whenever required
const journey = {
    from: 'HYB',
    to: 'VSKP',
    date: '20-01-2027',
    travelClass: 'SL'
};

For AC 3 Tier:
travelClass: '3A'
