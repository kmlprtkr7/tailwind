## tailwind

# it has its own reset to clear out browser css
# u can choose what u want in build
# u can easily find reqd. class name by ctrl + space
# it follows class str & not id
# 3 layers - base (body, h1), components (.btn) & utilities (.text-2xl)
# avoid components, use utilities in tw
# utilities r small clases
# can see css by hovering over class name
# margin padding are usually multiples of 4 - p-1 = padding 4px
# create theme, variables which convert to classes & give font to single tag
# class="hover:text-zinc-200 hover:bg-white/10"
# trnsition class
# @apply directive - apply all classes to 1 class
# parent has 'group' class - then children can have class="group-hover: block"
# "hidden md-flex" to show flex on md device - responsiveness
# @custom-variant group-open - variants like group-hover, group-open: text-lg
# top-[62px] generates classname
# attributes[], states :
# sibling character ~
# backdrop-blur-md
# placeholder-red-50
# caret-red-500 - for input cursor
# valid data types - no duration type, use * then
# snap-x - for scroll x snap effect 
# snap-center for carousel center image effect
# scroll-smooth - for carousel
# -top-8 = top: -32px
# :dark variant
# !hidden classname - for important
# dark: !inline
# dark interacts with system dark theme setting too
# dark mode docs on website
# overwrite system's dark theme & write your own with custom variant