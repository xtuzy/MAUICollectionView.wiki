ScrollView on Android and Windows will translate canvas before scroll event, if fix a view accroding to ScrollY, it will jitter when fast scroll.

When i gooogle how to impliment sticky scrollview on Android, i find rwo library:
- [StickyScrollView](https://github.com/likebamboo/StickyScrollView)
    It define sticky view out of scrollview, according to scroll event show and hiden.
- [StickyScrollViewItems](https://github.com/emilsjolander/StickyScrollViewItems)
    It override dispatchDraw, will still draw sticky view on canvas, and re dispatch touch event to this view let it still get event.
- [StickHeadScrollView](https://github.com/panch1993/StickHeadScrollView)
    It use nestscrollview as container, data show in child scroll view, header in this nestscrollview.


First solution is complex, but crossplatform.