This page lists "weird stuff" that has come to surface from working on the blackbox tests. Given the framework explores the solution space more widely than traditional testing approaches, there are a lot more findings that make us go "uh...".

## Clearing simulation sleeps proportionally to amount

The larger the amount you attempt to clear, the longer it will take. That's a bit unfortunate, given the system tests (for example) typically use €58.42 as the payment amount, resulting in each payment sleeping for nearly 6 seconds. Yay for faster tests! https://github.com/bluecodecom/scheme-services/pull/6059

This came up in blackbox tests, because every so often the framework would try making a payment with a (very) large amount causing a timeout: since the sleep is proportional to the cleared amount, at some point the artificial processing delay would just be too long.