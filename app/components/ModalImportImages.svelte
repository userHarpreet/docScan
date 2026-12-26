<script lang="ts">
    import { Template } from '@nativescript-community/svelte-native/components';
    import { NativeViewElementNode } from '@nativescript-community/svelte-native/dom';
    import { Pager } from '@nativescript-community/ui-pager';
    import { AndroidActivityBackPressedEventData, Application, GridLayout, Page } from '@nativescript/core';
    import { closeModal } from '@shared/utils/svelte/ui';
    import { onDestroy, onMount } from 'svelte';
    import CActionBar from '@shared/components/CActionBar.svelte';
    import CropView from '~/components/common/CropView.svelte';
    import { lc } from '~/helpers/locale';
    import { isEInk } from '~/helpers/theme';
    import { ImportImageData } from '~/models/OCRDocument';
    import { confirmGoBack, onBackButton } from '~/utils/ui';
    import { colors, fontScale, windowInset } from '~/variables';
    import PageIndicator from './common/PageIndicator.svelte';

    let page: NativeViewElementNode<Page>;
    let pager: NativeViewElementNode<Pager>;

    let { colorBackground, colorOnBackground, colorPrimary } = $colors;
    // technique for only specific properties to get updated on store change
    $: ({ colorBackground, colorOnBackground, colorPrimary } = $colors);
    const visualState = isEInk ? colorBackground : '#0B0E14';
    const textColor = isEInk ? colorOnBackground : 'white';

    export let items: ImportImageData[] = [];
    function onTapFinish() {
        closeModal(items);
    }
    function onGoBack() {
        if (items.length > 1) {
            confirmGoBack({ message: lc('sure_cancel_import'), onGoBack: closeModal });
        } else {
            closeModal(undefined);
        }
    }
    const onAndroidBackButton = (data: AndroidActivityBackPressedEventData) =>
        onBackButton(page?.nativeView, () => {
            if (items.length > 1) {
                data.cancel = true;
                onGoBack();
            }
        });

    onMount(() => {
        if (__ANDROID__) {
            Application.android.on(Application.android.activityBackPressedEvent, onAndroidBackButton);
        }
    });
    onDestroy(() => {
        if (__ANDROID__) {
            Application.android.off(Application.android.activityBackPressedEvent, onAndroidBackButton);
        }
    });

    let currentIndex = 0;
    $: currentItem = items[currentIndex];
    function onSelectedIndex(event) {
        currentIndex = event.object.selectedIndex;
    }
    function changePage(delta) {
        currentIndex += delta;
    }

    function resetCrop() {
        const item = items[currentIndex];
        const shouldInverse = item.imageRotation % 180 !== 0;
        const imageWidth = shouldInverse ? item.imageHeight : item.imageWidth;
        const imageHeight = shouldInverse ? item.imageWidth : item.imageHeight;
        DEV_LOG && console.log('resetCrop', item);
        item.quads = item.quads.map((quad) => [
            [0, 0],
            [imageWidth, 0],
            [imageWidth, imageHeight],
            [0, imageHeight]
        ]);
        pager.nativeView.refreshVisibleItems();
    }

    function getCurrentCropView() {
        return pager?.nativeView?.getChildView(currentIndex)?.getViewById<GridLayout>('cropView');
    }

    async function onUndo() {
        getCurrentCropView().notify({ eventName: 'undo' });
    }
    async function onRedo() {
        getCurrentCropView().notify({ eventName: 'redo' });
    }
    async function onUndosChanged() {
        //trigger update
        items = items;
    }
</script>

<page bind:this={page} id="modalImport" actionBarHidden={true} statusBarStyle={isEInk ? 'light' : 'dark'}>
    <gridlayout class="pageContent" backgroundColor={visualState} columns="auto,*,auto" rows="auto,*,auto,auto,auto" android:paddingBottom={$windowInset.bottom}>
        <!-- Top Bar: 4 wide Maroon pill buttons (Back, Undo, Redo, Full Image) -->
        <gridlayout
            backgroundColor={visualState}
            colSpan={3}
            columns="*,10,*,10,*,10,*"
            padding="10 14 10 14"
            android:paddingTop={10 + $windowInset.top}
            row={0}>
            <gridlayout backgroundColor={colorPrimary} borderRadius={26} col={0} height={52} on:tap={onGoBack}>
                <label class="mdi" color="white" fontSize={30} horizontalAlignment="center" text="mdi-arrow-left" verticalAlignment="center" />
            </gridlayout>
            <gridlayout
                backgroundColor={colorPrimary}
                borderRadius={26}
                col={2}
                height={52}
                isEnabled={currentItem?.undos.length > 0}
                opacity={currentItem?.undos.length > 0 ? 1 : 0.4}
                on:tap={onUndo}>
                <label class="mdi" color="white" fontSize={30} horizontalAlignment="center" text="mdi-undo" verticalAlignment="center" />
            </gridlayout>
            <gridlayout
                backgroundColor={colorPrimary}
                borderRadius={26}
                col={4}
                height={52}
                isEnabled={currentItem?.redos.length > 0}
                opacity={currentItem?.redos.length > 0 ? 1 : 0.4}
                on:tap={onRedo}>
                <label class="mdi" color="white" fontSize={30} horizontalAlignment="center" text="mdi-redo" verticalAlignment="center" />
            </gridlayout>
            <gridlayout backgroundColor={colorPrimary} borderRadius={26} col={6} height={52} on:tap={resetCrop}>
                <label class="mdi" color="white" fontSize={30} horizontalAlignment="center" text="mdi-arrow-expand-all" verticalAlignment="center" />
            </gridlayout>
        </gridlayout>

        <pager bind:this={pager} id="pager" colSpan={3} disableSwipe={true} {items} row={1} selectedIndex={currentIndex} transformers="zoomOut" on:selectedIndexChange={onSelectedIndex}>
            <Template let:item>
                <CropView {...item} on:undosChanged={onUndosChanged} />
            </Template>
        </pager>
        <PageIndicator colSpan={3} horizontalAlignment="right" margin="8 14 0 0" row={2} scale={$fontScale} text={`${currentIndex + 1}/${items.length}`} />
        <gridlayout
            backgroundColor="#262D3B"
            borderRadius={26}
            height={52}
            horizontalAlignment="left"
            margin="4 0 4 14"
            row={3}
            verticalAlignment="center"
            visibility={currentIndex > 0 ? 'visible' : 'hidden'}
            width={52}
            on:tap={() => changePage(-1)}>
            <label class="mdi" color="white" fontSize={32} horizontalAlignment="center" text="mdi-chevron-left" verticalAlignment="center" />
        </gridlayout>
        <label col={1} color={textColor} fontSize={16} fontWeight="600" padding="6 8" row={3} text={lc('crop_edit_doc')} textAlignment="center" textWrap={true} verticalAlignment="center" />
        <gridlayout
            backgroundColor="#262D3B"
            borderRadius={26}
            col={2}
            height={52}
            horizontalAlignment="right"
            margin="4 14 4 0"
            row={3}
            verticalAlignment="center"
            visibility={currentIndex < items.length - 1 ? 'visible' : 'hidden'}
            width={52}
            on:tap={() => changePage(1)}>
            <label class="mdi" color="white" fontSize={32} horizontalAlignment="center" text="mdi-chevron-right" verticalAlignment="center" />
        </gridlayout>
        <gridlayout
            backgroundColor={colorPrimary}
            borderRadius={20}
            colSpan={3}
            columns="auto,auto"
            height={60}
            horizontalAlignment="center"
            margin="10 16 14 16"
            padding="0 32"
            row={4}
            width="92%"
            on:tap={onTapFinish}>
            <gridlayout colSpan={2} columns="auto,auto" horizontalAlignment="center" verticalAlignment="center">
                <label class="mdi" color="white" fontSize={28} text="mdi-check" verticalAlignment="center" />
                <label col={1} color="white" fontSize={20} fontWeight="bold" marginLeft={10} text={lc('save').toUpperCase()} verticalAlignment="center" />
            </gridlayout>
        </gridlayout>
    </gridlayout>
</page>
