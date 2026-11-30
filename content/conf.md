<style>
/* variables defined in monospace.css */
.conf-list td {
border: none;
}
.conf-list td:first-child {
text-align: right;
border-right: var(--border-thickness) solid var(--text-color);
white-space: nowrap;
width: 20ch;
}
.conf-list td:last-child {
text-align: left;
}
#footer-gentoo-butterfly {
padding: 10% 20% 10% 20%;
}
</style>
# all my confs

Welcome to the jungle. I'll be succinct.

My configuration topics are sorted into:

1. Fun —— has a patch I wrote, or has nice exposition
2. Boring —— obvious, plumbing, nothing new to the table.
Only here so that the <em class="purple">funroll</em> tangler
can extract code blocks into my system conf files.

Within these categories, articles
are sorted by alphabet.

## fun

I love Gentoo!

<table class="conf-list">
  <tr>
    <td><a href="/conf/art">art ⇒</a></td>
    <td>I stop you from disabling QoL features for no good reason,
      and explain how ImageMagick, GIMP, and Krita
      <em class="blue">USE</em> flags compare with Arch Linux PKGBUILDs.
    </td>
  </tr>
  <td><a href="/conf/books">books ⇒</a></td>
  <td>I write a darkmode patch for Foliate,
    an epub reader.
  </td>
  </tr>
  <tr>
    <td><a href="/conf/boot">boot ⇒</a></td>
    <td>How I boot from a unified kernel image.
      Covers the "why", and links to the "how".</td>
  </tr> 
  <tr>
    <td><a href="/conf/citrix">citrix ⇒</a></td>
    <td>I discuss the Gentoo Package Manager Specification and
      its effects on Citrix.</td>
  </tr>
  <tr>
    <td><a href="/conf/desktop">desktop ⇒</a></td>
    <td>I patch Hyprland so that two mutually exclusive gesture
      animations are mutually inclusive. Then I discuss packaging
      Aylur's GTK Shell, and add some theming plumbing.</td>
  </tr>
  <tr>
    <td><a href="/conf/gaijin">gaijin ⇒</a></td>
    <td>I set up Japanese input support via fcitx5+mozc, disable its LTO,
      and fix garbled characters on Japanese zipfile unzipping.</td>
  </tr>
  <tr>
    <td><a href="/conf/graphics">graphics ⇒</a></td>
    <td>I install custom completions for prime-run
      via Portage install hook. Otherwise, I do boring flag plumbing.</td>
  </tr>
  <tr>
    <td><a href="/conf/jumbo-builds">jumbo builds ⇒</a></td>
    <td>I try to be clever about getbinpkg, but fail
      due to bug #337456. I also discuss source-based distros.</td>
  </tr>
  <tr>
    <td><a href="/conf/kernel">kernel ⇒</a></td>
    <td>I give a script for a kernel chore and discuss
      the "subtractive" approach to kernel configuration.</td>
  </tr>
  <tr>
    <td><a href="/conf/make.conf">make.conf ⇒</a></td>
    <td>I workaround a mold linker bug and set up compile-time niceness.
      I also set up module signing for secure boot.
      Other than that, I set up march=native, LTO, global <em class="blue">USE</em>
      and MAKEOPTS obviously.
      <em class="red">Unfinished article.</em></td>
  </tr>
  <tr>
    <td><a href="/conf/math">math ⇒</a></td>
    <td>I explain TeXLive LaTeX flags, fix R compilation by disabling LTO, then set up a keyring for Overleaf git tokens.</td>
  </tr>
  <tr>
    <td><a href="/conf/music">music ⇒</a></td>
    <td>I briefly celebrate the ebuild report I made about MuseScore
      that was fixed in 4.6.3.</td>
  </tr>
  <tr>
    <td><a href="/conf/nix">nix ⇒</a></td>
    <td>I mutter in the vague direction of NixOS (while still using systemwide
      nix-shell and flakes via the nix-guix overlay).
      Mostly <em class="blue">USE</em> flag plumbing.</td>
  </tr>
  <tr>
    <td><a href="/conf/nsxiv">nsxiv ⇒</a></td>
    <td>I patch the nsxiv image viewer to have a transparent
      background, with minor extra edits.</td>
  </tr>
  <tr>
    <td><a href="/conf/overlay-funroll">overlay-funroll ⇒</a></td>
    <td>I set up my custom overlay,
      <em class="purple">overlay-funroll</em>.
      <em class="red">Unfinished article.</em>
    </td>
  </tr>
  <tr>
    <td><a href="/conf/reading">reading ⇒</a></td>
    <td>I briefly patch default dark mode into app-text/evince.
    I also set up distro-agnostic Zathura+LazyVim synctex.</td>
  </tr>
  <tr>
    <td><a href="/conf/screenshot">screenshot ⇒</a></td>
    <td>I patch three changes into the <em>swappy</em> screenshot
      editor: better keybinds, a not-accepted crop-tool pr, and
      basic rotation.</td>
  </tr>
  <tr>
    <td><a href="/conf/sound">sound ⇒</a></td>
    <td>I explain pipewire-pulse via a Gentoo NEWS item, compile easyeffects
      with some trimming,
      then add an install hook to fix media-sound/deep-filter's libdeep_filter_ladspa.so
      for use with easyeffects.</td>
  </tr>
  <tr>
    <td><a href="/conf/terminal">terminal ⇒</a></td>
    <td>I migrate from foot to kitty, patch out two annoyances, and
      show why kitty isn't actually a RAM use obliterator.</td>
  </tr>
  <tr>
    <td><a href="/conf/video">video ⇒</a></td>
    <td><em class="red">Unfinished article.</em></td>
  </tr>
  <tr>
    <td><a href="/conf/zswap">zswap ⇒</a></td>
    <td>Define and implement zswap.</td>
  </tr>
</table>

## boring

I hate Gentoo.

<table class="conf-list">
  <tr>
    <td><a href="/conf/binrepos.conf">binrepos.conf ⇒</a></td>
    <td>I use a non-hardened binary host harmlessly on a hardened x86-64-v3 system.</td>
  </tr>
  <tr>
    <td><a href="/conf/browser">browser ⇒</a></td>
    <td>I avoid the X <em class="blue">USE</em> flag
      on Mullvad Browser to avoid Gentoo-specific library issues. </td>
  </tr>
  <tr>
    <td><a href="/conf/clipboard">clipboard ⇒</a></td>
    <td>I set up obvious Tesseract <em class="blue">USE</em>
      flags for image-to-text recognition.</td>
  </tr>
  <tr>
    <td><a href="/conf/debug">debug ⇒</a></td>
    <td>I follow the Gentoo Wiki to add valgrind support to glibc.</td>
  </tr>
  <tr>
    <td><a href="/conf/editor">editor ⇒</a></td>
    <td>I enable obvious <em class="blue">USE</em> flags for LazyVim.</td>
  </tr>
  <tr>
    <td><a href="/conf/firmware">firmware ⇒</a></td>
    <td>I prod at a worthless use of Gentoo's
      <em class="blue">savedconfig</em> feature. <em class="red">Unmaintained.</em></td>
  </tr>
  <tr>
    <td><a href="/conf/fonts">fonts ⇒</a></td>
    <td>I fix some font bugs (characters rendering too small) and add Nerd Fonts - Source Code Pro.</td>
  </tr>
  <tr>
    <td><a href="/conf/games">games ⇒</a></td>
    <td>I plumb at nonsense with Wine. Then I enable kernel splitlock.
      Worth a look if you're having trouble, but rather boring. <em class="red">Unfinished article.</em></td>
  </tr>
  <tr>
    <td><a href="/conf/gnome-deps">gnome-deps ⇒</a></td>
    <td>Boring flag plumbing.</td>
  </tr>
  <tr>
    <td><a href="/conf/machine-learning">ml ⇒</a></td>
    <td>Boring flag plumbing.</td>
  </tr>
  <tr>
    <td><a href="/conf/office">office ⇒</a></td>
    <td>Boring flag plumbing.</td>
  </tr>
  <tr>
    <td><a href="/conf/programming-languages">program langs ⇒</a></td>
    <td>Boring flag plumbing. <em class="red">Unfinished article.</em></td>
  </tr>
  <tr>
    <td><a href="/conf/random-libs">random-libs ⇒</a></td>
    <td>Boring flag plumbing for miscellaneous libs.</td>
  </tr>
  <tr>
    <td><a href="/conf/shell">shell ⇒</a></td>
    <td>I briefly set up the dash shell and plug my zsh theme.</td>
  </tr>
  <tr>
    <td><a href="/conf/tor">tor ⇒</a></td>
    <td>I setup torbrowser-launcher::torbrowser in three lines.</td>
  </tr>
</table>

## claimer

Sometimes writers put a disclaimer at the end of their work.

I claim <em>everything</em> (ˆ𐃷ˆ)

<div id="footer-gentoo-butterfly">
  <img src="/butterfly.svg" alt="A Gentoo butterfly" id="top-hero-gentoo-butterfly">
</div>
